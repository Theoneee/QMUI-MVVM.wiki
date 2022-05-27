Core里面直接引入了RxHttp作为网络请求

1. 引入RxHttp注解

```gradle
kapt "com.github.liujingxing.rxhttp:rxhttp-compiler:$rxhttpVersion"
```

2. 实体继承IReponse<T>

```kotlin
data class Response<T>(
    val errorCode: Int,
    val errorMsg: String?,
    val data: T?
) : IResponse<T> {

    override fun isSuccess(): Boolean = errorCode == 0

    override fun getResponse(): T? = data

    override fun getMsg(): String? = errorMsg

    override fun getCode(): Int = errorCode
}
```

3. 添加解析器

```kotlin
@Parser(name = "Response")
open class ResponseParse<T> : TypeParser<IResponse<T>> {

    protected constructor() : super()

    constructor(type: Type) : super(type)

    @Throws(IOException::class)
    override fun onParse(response: okhttp3.Response): IResponse<T> {
        //第一步，解析code、msg字段，把data当成String对象
        val data: Response<String> = response.convertTo(Response::class, String::class.java)
        var t: T? = null
        if (data.isSuccess()) {
            //第二步，取出data字段，转换成我们想要的对象
            t = GsonUtil.getObject<T>(data.getResponse(), types[0])
        }
        if (t == null && types[0] === String::class.java) {
            //判断我们传入的泛型是String对象，就给t赋值""字符串，确保t不为null
            t = data.getMsg() as T
        }
        if (data.getCode() != 0 || t == null) {
            throw ParseException(data.getCode().toString(), data.getMsg(), response)
        }
        return Response(data.getCode(),data.errorMsg,t)
    }

}
```

**写完后build一下**。

4. 仓库里添加请求

```kotlin
    /**
     * 获取用户信息
     * @return User?
     */
    fun getUserInfo(): Await<IResponse<User>> {
        return RxHttp.get(Url.USER)
            .toResponse<User>()
    }
```

5. 编写Request

```kotlin
class UserRequest:BaseRequest<User>() {

     override suspend fun requestServer(vararg params: Any) {
         requestAwait(ApiRepository.INSTANCE.getUserInfo())
    }

}

```

6. 将请求放在需要的ViewModel里

```kotlin
class UserViewModel : BaseViewModel() {

    val mRequest = UserRequest()

    fun requestUserInfo(){
        launch {
            mRequest.requestServer()
        }
    }

}

```

7. UI里请求和获取
```kotlin
class UserFragment:BaseCoreFragment<UserViewModel,FragmentUserBinding>(){

  ooverride fun initData(){
     // 发起请求
     getViewModel().requestUserInfo()
  }
   
  override fun createObserver() {
        getViewModel().mRequest.run {
            getResponseLiveData().observe(this@MineFragment) {
               // 这里的it是IResponse<User>
                setUserInfo(it.getResponse()!!)
            }
            getErrorLiveData().observe(this@MineFragment) {
                showFailTipsDialog(it)
            }
            getStateLiveData().observe(this@MineFragment) {
               
            }
        }
    }

}

```




