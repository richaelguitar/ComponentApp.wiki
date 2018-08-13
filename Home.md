## 搞起
   >  随着项目的模块越来越多，项目的不断迭代导致模块间耦合非常严重，导致维护起来麻烦，动一发而系全身。改一个功能点后整个流程都需要重新测试一遍，这样造成了非常低的效率。所以我们需要把项目解耦，尽量做到编译时每个模块单独运行，运行时再依赖。每次修改完某个功能点后不需要测试整个流程，只需要进行单独模块测试就行啦。首先我们需要对项目进行模块划分，比如我们有一个电商app，大致可以分为主模块（首页，启动页），分类，购物车，我的，订单模块；如下图：
![](https://github.com/richaelguitar/images/blob/master/one.png)
## 定义模式切换
  >  之前我们说到组件化的思想在于编译时模块独立，运行时依赖。所以我们需要定义2个标识，isRunModlue,isDebug来控制开关；我们在gradle.propertis里面定义这两个变量，isRunModule为true的时候就模块单独运行，为false的时候就是整个模块运行。这里我不仅仅定义了isModuleRun，还定义了isDebug，是不是感觉有些奇怪，不是可以通过BuildConfig.Debug来判断当前是否是Debug模式么，因为我们的url配置信息都是写在BaseModule中以便于所有的Module调用，他是一个Library，关于Library这里还有一个问题注意下，由于Library的Module打包方式是使用release模式打包的，所以BuildConfig.Debug永远是false，所以我们需要额外定义一个变量isDebug，然后手动在Debug跟Release中进行切换，然后在BaseModule的gradle中进行判断。这里isDebug是可选的，根据具体情况使用。
>    写到这里我们肯定有很多问题，比如app启动后必须主页面要展示四个模块，所以说我们要在MainModule里面访问到其他几个模块，可是这样就出现问题了，我们编译时是单独的，各个模块不相互依赖，那这样就跟我们的目标背道而驰了。这个时候我们就需要用到java的核心反射机制了。这样一想Android底层的机制就是java反射啊，我们只是返璞归真的借鉴而已。所以在app组件化这个框架里面我们最核心的就是用反射的思想去解决编译时的问题。
## 模块配置
	我们在所有的模块的build.gradle里面使用开关进行组件化运行或者单独模块运行，各个业务模块都需要进行这个配置，如下：

`if(isRunModule.toBoolean()){`
    `apply plugin: 'com.android.application'`
`}else{`
    `apply plugin: 'com.android.library'`
`}`

> 	然后还需要设置applicationId 

`defaultConfig {`
         `if(isRunModule.toBoolean()){`
             `applicationId  appId["cart"]`
         `}`
        `//省略其他```配置`

     `}`

> 	然后设置resourceSet目录，因为我们单独模块运行的时候需要有入口参数
、、、
sourceSets{
        main {
            if(isRunModule.toBoolean()){
                manifest.srcFile 'src/main/single/AndroidManifest.xml'
            } else{
               manifest.srcFile 'src/main/AndroidManifest.xml'
               //正式打包的时候把单独运行的xml文件移除
                kotlin{
                    exclude '**/single/**'
                }
            }
        }
    }
、、、
## 依赖问题
	这里我们有librarymodule（主要是一些封装的工具库，比如网络请求，图片处理，权限处理或者第三方库等）这里是模块的最顶级
	这里的basemodule模块是我们封装的一些公共父类，公共资源之类的，这里依赖librarymodule就好。
	routermoudle模块是我们的核心模块，这里封装了每个模块组件进行通信的公共接口，包括跳转之类的。这里依赖basemodule就好了
	剩下的业务模块都只依赖RouterModule。这样我们就完美解决了各组件之间的相互依赖和嵌套依赖。
	
## 组件通信
	RouterModule是我们的核心模块主要是作为组件通信的桥梁，在这个模块封装一些公共接口。由于各个业务模块只依赖Router这个模块，目录如图:
![](https://github.com/richaelguitar/images/blob/master/two.png)

	具体代码拿ICartService来说，如下：
```
interface ICartService : ICoreService{
    //添加购物车
    fun addCart(goodsId:String?,quantity:Int):Boolean
    //跳转到购物车
    fun goCart()
    //显示购物车数量
    fun showCartCount():Int



}
```
	我们只需在CartModule实现这个接口就好了，我们看具体实现类：（这里不用管实现的具体逻辑，每个场景实现的业务场景不一样）
```
class CartServiceImpl:ICartService{

    var mContext:Context? = null
    var uri: Uri ?= null

    init {
        this.uri = Uri.parse("content://com.kad.app.data/cart")
    }

    override fun addCart(goodsId: String?,quantity:Int): Boolean {

        val values = ContentValues()
        values!!.put("goods_id",goodsId)
        values!!.put("quantity",quantity)

        val uri:Uri = mContext!!.contentResolver.insert(uri,values)
        if(uri!!.lastPathSegment.toInt()>0){
            return true
        }
        return false
}

    override fun init(context: Context) {
        mContext = context
    }


    override fun showList() {

    }

    override fun showDetail(id: String) {

    }

    override fun goCart() {
        val intent = Intent(mContext,CartActivity::class.java)
        if(Build.VERSION.SDK_INT < Build.VERSION_CODES.N){
            intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
        }
        mContext!!.startActivity(intent)
    }

    override fun showCartCount(): Int {
        var count:Int = 0
        val cursor:Cursor = mContext!!.contentResolver.query(uri, arrayOf("quantity"),null,null,null)
        if(cursor!!.count>0){
            while (cursor.moveToNext()){
                count+= cursor.getString(cursor.getColumnIndex("quantity")).toInt()
            }
        }
        cursor.close()
        return count
    }
}
```
	其他业务模块也如此，只需要实现自己的业务逻辑就好了，虽然所有的业务模块都是依赖了RouterModule，并且在该模块都定义了公共接口，但是实现类却在我们各个业务模块实现，那么我们如何在各个模块访问呢？我们还是用反射来解决这个问题。我们必须封装一个反射类工具来解决我们的问题，代码如下：
```
object ReflectUtils {

    fun getFragment(className: String): Fragment?{
        val fragment: Fragment
        try {
            fragment = Class.forName(className).newInstance() as Fragment
        } catch (ex: Exception) {
            ex.printStackTrace()
            return null
        }

        return fragment
    }

    fun startActivityWithName(context: Context, className: String) {
        var clazz: Class<*>? = null
        try {
            clazz = Class.forName(className).newInstance() as Class<*>
            startActivity(context, clazz)
        } catch (ex: Exception) {
            ex.printStackTrace()
        }
    }

    private fun startActivity(context: Context, clazz: Class<*>?) {

        context.startActivity(Intent(context, clazz))
    }

    fun getICoreService(className: String): ICoreService?{
        val service: ICoreService?

        try {
            service = Class.forName(className).newInstance() as ICoreService
        }catch (ex:Exception){
            ex.printStackTrace()
            return null
        }

        return service
    }
}

```
	这里我们就想着那我们的接口实现类是在什么时候实例化好呢？一般我们都是在要用的时候才实例化，但是这里我们有一个更好的方法，就是使用单例模式，然后再app入口Application的继承类里面实现注册，这样也便于统一管理和扩展。这里封装代码如下：
```
class CoreServiceManager private constructor(context: Context) {

    //由于content是在Application中的onCreate里初始化，所以不担心内存泄漏的问题
    private var context: Context? = null

    private val mainService:IMainService?
    private val cartService:ICartService?
    private val goodsService:IGoodsService?
    private val userService:IUserService?


    val iMainService: IMainService
        get() {
            mainService!!.init(context!!)
            return mainService
        }

    val iCartService: ICartService
        get() {

            cartService!!.init(context!!)
            return cartService
        }


    val iGoodsService: IGoodsService
        get() {
            goodsService!!.init(context!!)
            return goodsService
        }


    val iUserService: IUserService
        get() {
            userService!!.init(context!!)
            return userService
        }

    init {
        this.context = context
        this.mainService  = ReflectUtils.getICoreService(ServicePath.MAIN_PATH.toString()) as IMainService?
        this.cartService = ReflectUtils.getICoreService(ServicePath.CART_PATH.toString()) as ICartService?
        this.goodsService = ReflectUtils.getICoreService(ServicePath.GOODS_PATH.toString()) as IGoodsService?
        this.userService = ReflectUtils.getICoreService(ServicePath.USER_PATH.toString()) as IUserService?
    }

    companion object {

        private var coreServiceManager: CoreServiceManager? = null

        fun instance(context: Context) {
            if (coreServiceManager == null) {
                synchronized(CoreServiceManager::class.java) {
                    if (coreServiceManager == null) {
                        coreServiceManager = CoreServiceManager(context)
                    }
                }
            }
        }

        val instance: CoreServiceManager
            get() {
                try {
                    if (coreServiceManager == null) {
                        throw NullPointerException("必须先调用instance方法进行初始化")
                    }
                }catch (ex:Exception){
                    ex.printStackTrace()
                }
                return coreServiceManager!!
            }
    }


}

```
	我们在需要用到的地方直接调用就好，这个类必须放在RouterModule里。这样我们就解决了注册的问题。
	
## 资源冲突问题
    由于业务模块太多难免会出现资源id重复的问题，但是我们这里有2种方式去解决这个问题，第一是约定命名方式，不要重复，如果必须要重复就直接放公共模块里面，这样的造成沟通成本；第二是直接在每个业务模块的build.gradle里面配置资源前缀，这样就不会有重复的，比如cartmodule模块，我们只需要配置资源前缀，如：
```
resourcePrefix "cart_"

```
##最后
	项目组件化运行了一段时间，通过划分Module，单独调试，确实大大提升了开发效率，随着使用的时间的推移，也在对组件化的理解也进一步加深，也在不断地完善，下面几点是在组件化过程中总结的一些经验。

		Module划分：在划分Module的时候没必要划分地太细，但是要严格按照业务来划分，这样单独调试对于习作开发才有意义。
		Module隔离：业务Module之间应该是相互隔离不可见的，不能相互依赖，如果相互之间需要通信，则必须经过路由转发，便于统一管理。
		面向接口编程：不管是也业务Module还是BaseModule、LibraryModule以及RouterModule，在对外提供服务的时候尽可能的以接口的形式，不同的Module对外提供的服务接口应该都有一个共同的抽象父类，便于管理。
		防止循环依赖：循环依赖就是A依赖B，B依赖A,在运行期间动态添加依赖的时候，一定要考虑这个依赖是否被添加到项目中去了，所谓添加到项目中就是但凡被其它的Module进行依赖过就算添加进项目中，不然很容易造成循环依赖。

