# LongTake : 

[ModuleBase](##remd-me-modulebase)

[HelperModule](#remd-me-helpermodule)

[Loader](#remd-me-loader)

[Easing](#remd-me-easing)

[Bitmap
](#remd-me-bitmap
)

[Container(width,height)
](#remd-me-container(width,height)
)

[LongTake(canvasDom,width,height)
](#remd-me-longtake(canvasdom,width,height)
)

[Animate(options)](#remd-me-animate(options))

[Sprite(name)
](#remd-me-sprite(name)
)

## ModuleBase
<span style='width:100%; display:inline-block;'>所有的模塊父類</span>


***
### Function
#### each(array|object,callback)
<span style='width:100%; display:inline-block;'>跑一個迴圈</span>


#### systemError(functionName,maessage,object)
<span style='width:100%; display:inline-block;'>於console呼叫錯誤，中斷程序並顯示錯誤的物件</span>


## HelperModule
<span style='width:100%; display:inline-block;'>具擴展性的多元物件</span>


***
### Function
#### sinByRad(deg)
<span style='width:100%; display:inline-block;'>獲取角度轉換弧度後的sin值</span>


<span style="color:pink">return</span> : {number}


#### cosByRad(deg)
<span style='width:100%; display:inline-block;'>獲取角度轉換弧度後的cos值</span>


<span style="color:pink">return</span> : {number}


#### getVector(deg,distance)
<span style='width:100%; display:inline-block;'>獲取向量</span>


<span style="color:pink">return</span> : {x,y}


#### randInt(min,max)
<span style='width:100%; display:inline-block;'>求整數範圍內的隨機值</span>


<span style="color:pink">return</span> : {number}


#### getVisibility(view)
<span style='width:100%; display:inline-block;'>檢測目前螢幕裝置大小</span>


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">string</span> <font color="#e30090">view</font> xs, sm, md, le, xl


<span style="color:pink">return</span> : {boolean}


## Loader
<span style='width:100%; display:inline-block;'>針對圖片預載入的載具</span>


***
### Function
#### onload(callback)
<span style='width:100%; display:inline-block;'>等待載入完成，若載入已完成，直接執行callback</span>


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">function</span> <font color="#e30090">callback</font> 載入完成時執行


#### start(loading)
<span style="border-radius:3px; background-color:#687489; color:#FFF; padding:2px 6px; text-align:center">async</span>

<span style='width:100%; display:inline-block;'>執行載入</span>


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">function(completed,length)</span> <font color="#e30090">loading</font> 載入時觸發的事件


#### add(name,src)
<span style='width:100%; display:inline-block;'>加入一個等待載入檔案</span>


#### validateFile(file)
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>驗證檔案是否正確</span>


#### get(name)
<span style='width:100%; display:inline-block;'>取得一個載入完畢的檔案</span>


#### close(name)
<span style='width:100%; display:inline-block;'>清除快取釋放記憶體</span>


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">string</span> <font color="#e30090">name</font> 當此值沒有輸入，將清空全部


## Easing
<span style="border-radius:3px; background-color:#687489; color:#FFF; padding:2px 6px; text-align:center">static</span>

<span style='width:100%; display:inline-block;'>取得緩動函數的靜態物件</span>


<span style="color : yellow">link</span> : [{支援表}](https://easings.net/zh-tw)


***
### Function
#### get(name)
<span style='width:100%; display:inline-block;'>獲取相對應的緩動函數</span>


## Bitmap
<span style='width:100%; display:inline-block;'>為掌管位圖的物件
</span>


***
### Member
<font color="#e30090">offscreenCanvasSupport</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__boolean__</span>

 是否支援離屏渲染


<font color="#e30090">canvas</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__element__</span>

 內部指向的離屏canvas


<font color="#e30090">context</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__object__</span>

 cavnas 2d context


<font color="#e30090">cache</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__boolean__</span>

 是否為快取狀態


<font color="#e30090">imgData</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__object__</span>

 由context.getImageData取得的int8Array位圖元素


<font color="#e30090">imgBitmap</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__object__</span>

 由快取產生的圖片buffer


### Function
#### getRenderTarget()
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>獲取渲染目標
</span>


#### resize(width,height)
<span style='width:100%; display:inline-block;'>調整畫布大小
</span>


#### clear()
<span style='width:100%; display:inline-block;'>清空畫布
</span>


#### cacheImageBitmap()
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>當此位圖快取時，將render target轉換成img or imagebitmap加速渲染
</span>


#### clearCache()
<span style='width:100%; display:inline-block;'>解除並清除圖片資料快取
</span>


#### getPixel(x,y)
<span style='width:100%; display:inline-block;'>取得位元位置的像素元素
</span>


#### getImageData()
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>獲取快取圖片資料
</span>


#### putImageData()
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>清空圖片並貼上圖片資料
</span>


## Container(width,height)
<span style='width:100%; display:inline-block;'>一個LongTake的靜態變體
</span>


***
### Member
<font color="#e30090">core</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__LongTake__</span>

 是否指向LongTakeCore


<font color="#e30090">stage</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__Sprite__</span>

 主精靈


<font color="#e30090">bitmap</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__Bitmap__</span>

 主位圖


<font color="#e30090">width</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 位圖寬(與位圖同步)


<font color="#e30090">height</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 位圖高(與位圖同步)


<font color="#e30090">pointerX</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 當此Container指向LongTakeCore時，該值會隨著鼠標或觸碰位置改變


<font color="#e30090">pointerY</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 當此Container指向LongTakeCore時，該值會隨著鼠標或觸碰位置改變


### Function
#### register(sprite)
<span style='width:100%; display:inline-block;'>當sprite優先註冊過事件，在 install container 的時候回補註冊至LongTake
</span>


#### post(data)
<span style='width:100%; display:inline-block;'>發送一個data給Container並觸發重渲染
</span>


#### getImageBitmap(callback)
<span style='width:100%; display:inline-block;'>獲取該Container的ImageBitmap
</span>


<span style="color:wheat" >callback</span> : <code>(ImageBitmap)
=> { do something... }</code>
#### addChildren(sprite)
<span style='width:100%; display:inline-block;'>加入一個子精靈
</span>


## LongTake(canvasDom,width,height)
<span style='width:100%; display:inline-block;'>核心
</span>


***
### Member
<font color="#e30090">width</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 繪製圖的寬


<font color="#e30090">height</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 繪製圖的高


<font color="#e30090">ticker</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 目前運行的偵數


<font color="#e30090">framePerSecond</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 最大FPS數


<font color="#e30090">baseFps</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 目前實際運行的fps


<font color="#e30090">viewScale</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 整體視圖倍率


<font color="#e30090">target</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__object__</span>

 目前運行的canvas


<font color="#e30090">targetRect</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__object__</span>

 目前運行的canvas實際大小


<font color="#e30090">container</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__Container__</span>

 主要運行的container，由本核心驅動內部精靈的update和event


<font color="#e30090">camera</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__object__</span>

 鏡頭物件


### Function
#### setFPS(fps)
<span style='width:100%; display:inline-block;'>設置動畫的FPS
</span>


#### close()
<span style='width:100%; display:inline-block;'>關閉這個Longtake
</span>


#### setCamera(x,y)
<span style='width:100%; display:inline-block;'>移動鏡頭至x,y
</span>


#### addEvent(eventName,callback)
<span style='width:100%; display:inline-block;'>監聽一個事件
</span>


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">function</span> <font color="#e30090">callback</font> 觸發事件


#### resetPointerCoordinate(event)
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>重新設定矯正過後的觸及位置
</span>


#### targetResize(width,height)
<span style='width:100%; display:inline-block;'>調整視圖canvas的大小
</span>


#### onWindowResize()
<span style='width:100%; display:inline-block;'>當畫面旋轉或縮放時觸發該function(自定義)
</span>


#### forElementResize(element,scale)
<span style='width:100%; display:inline-block;'>縮放視圖倍率至指定element大小(cover縮放模式)
</span>


#### addChildren(sprite)
<span style='width:100%; display:inline-block;'>加入一個精靈至container底下
</span>


## Animate(options)
<span style='width:100%; display:inline-block;'>一個動畫的載具</span>


<span style="color : yellow">link</span> : [{easing}](https://easings.net/zh-tw)


### <span style="color:cyan">options</span> 

 動畫選項 


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">number</span> <font color="#e30090">push</font> 每次前進的偵數


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">number</span> <font color="#e30090">begin</font> 起始時間


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">number</span> <font color="#e30090">duration</font> 持續時間


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">string</span> <font color="#e30090">easing</font> 緩動函數


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">boolean</span> <font color="#e30090">reverse</font> 反轉前進


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">boolean</span> <font color="#e30090">alternate</font> 巡迴播放


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">function</span> <font color="#e30090">action</font> 執行動作


***
### Function
#### validate(data)
<span style='width:100%; display:inline-block;'>驗證正確並賦予資料</span>


#### move()
<span style='width:100%; display:inline-block;'>往前推動一偵</span>


#### restart()
<span style='width:100%; display:inline-block;'>重起計算</span>


## Sprite(name)
<span style='width:100%; display:inline-block;'>建立一個動畫精靈，為LongTake的驅動核心
</span>


***
### Member
<font color="#e30090">width</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 精靈寬(和Bitmap同步)


<font color="#e30090">height</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 精靈高(和Bitmap同步同步)


<font color="#e30090">parent</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__Sprite__</span>

 父精靈


<font color="#e30090">children</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__array__</span>

 子精靈組


<font color="#e30090">skewX</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 傾斜X


<font color="#e30090">skewY</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 傾斜Y


<font color="#e30090">scaleWidth</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 放大寬


<font color="#e30090">scaleHeight</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 放大高


<font color="#e30090">rotation</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 旋轉


<font color="#e30090">opacity</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 透明度


<font color="#e30090">blendMode</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 合成模式


<font color="#e30090">screenScaleWidth</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 該精靈在最後顯示的總倍率寬


<font color="#e30090">screenScaleHeight</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 該精靈在最後顯示的總倍率高


<font color="#e30090">x</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 定位點X


<font color="#e30090">y</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 定位點Y


<font color="#e30090">z</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 高度，每次設定會重新排序


<font color="#e30090">anchorX</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 錨點X


<font color="#e30090">anchorY</font> - <span style="padding:3px; display:inline-block; color:#8c83af">__number__</span>

 錨點Y


### Function
#### isSprite(target)
<span style="border-radius:3px; background-color:#687489; color:#FFF; padding:2px 6px; text-align:center">static</span>

<span style='width:100%; display:inline-block;'>檢測一個物件是否為精靈
</span>


#### eachChildren(callback)
<span style='width:100%; display:inline-block;'>迭代所有子精靈
</span>


#### eachChildrenDeep(callback)
<span style='width:100%; display:inline-block;'>迭代所有子精靈(包含子精靈的子精靈)
</span>


#### super(name);
<span style='width:100%; display:inline-block;'>當實體化該精靈後，可以使用super呼叫實體化前的函式
</span>


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">string</span> <font color="#e30090">name</font> 呼叫函式名稱


#### install(main)
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>被加入LongTake時執行，並載入LongTake
</span>


#### create()
<span style='width:100%; display:inline-block;'>當被加入stage時呼叫該函式
</span>


#### resize(width,height)
<span style='width:100%; display:inline-block;'>調整精靈的bitmap大小
</span>


<span style="color:lightblue">@param</span> : <span style="padding:3px; display:inline-block; color:#8c83af">object|number</span> <font color="#e30090">width</font> 當傳入為具有width和height的物件，會調整成該大小


#### addChildren(sprite)
<span style='width:100%; display:inline-block;'>加入一個子精靈
</span>


#### sortChildren()
<span style='width:100%; display:inline-block;'>重新排列子精靈，當子精靈有Z值改變時會自動觸發
</span>


#### on(name,event,callback)
<span style='width:100%; display:inline-block;'>監聽一個事件
</span>


#### unon(name)
<span style='width:100%; display:inline-block;'>移除監聽的事件
</span>


#### scale(width,height)
<span style='width:100%; display:inline-block;'>設定放大倍率
</span>


#### setAnchor(x,y)
<span style='width:100%; display:inline-block;'>設定錨點
</span>


#### cache()
<span style='width:100%; display:inline-block;'>快取目前渲染的bitmap
</span>


#### unCache()
<span style='width:100%; display:inline-block;'>手動解除快取狀態
</span>


#### hidden()
<span style='width:100%; display:inline-block;'>隱藏
</span>


#### unHidden()
<span style='width:100%; display:inline-block;'>解除隱藏
</span>


#### getRealSize()
<span style='width:100%; display:inline-block;'>獲取該精靈實際呈現的大小
</span>


#### getRealPosition()
<span style='width:100%; display:inline-block;'>獲取精靈在畫布的準確位置
</span>


#### update()
<span style='width:100%; display:inline-block;'>每次渲染圖形時執行此函式，目的為精靈的動作
</span>


#### mainUpdate()
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>每次執行update時呼叫此函式，處理Z值更動的排序與移除子精靈
</span>


#### updateForChild(child)
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>呼叫子精靈更新
</span>


#### close()
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>移除自身的綁定資訊(容易出錯，請使用remove讓精靈在迭代過程中被移除)
</span>


#### remove()
<span style='width:100%; display:inline-block;'>移除自己於父精靈下
</span>


#### removeChild(sprite)
<span style='width:100%; display:inline-block;'>移除指定的子精靈
</span>


#### clearChildren()
<span style='width:100%; display:inline-block;'>移除全部的子精靈
</span>


#### removeChildrenByName(name)
<span style='width:100%; display:inline-block;'>移除指定name的精靈
</span>


#### removeChildrenByIndex(index)
<span style='width:100%; display:inline-block;'>移除指定index的精靈
</span>


#### filter(imgData)
<span style="color:pink">default</span> : null


<span style='width:100%; display:inline-block;'>渲染濾鏡的函式
</span>


#### render()
<span style='width:100%; display:inline-block;'>渲染bitmap的方法
</span>


#### mainRender()
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>主要渲染程序，包含渲染與濾鏡
</span>


#### renderForChild(child)
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>呼叫子精靈渲染
</span>


#### fromImage(img)
<span style='width:100%; display:inline-block;'>將精靈設置成img檔案的解析度，並將render宣告成渲染該圖片並快取
</span>


#### renderFilter(filter)
<span style="border-radius:3px; background-color:red; color:#FFF; padding:2px 6px; text-align:center">*private</span>

<span style='width:100%; display:inline-block;'>操作堆疊渲染的函式
</span>


#### inRect(x,y)
<span style='width:100%; display:inline-block;'>座標是否在精靈的矩形範圍內
</span>

