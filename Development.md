# Part 1: Core Layer

## Memory Management

在使用前必须包含以下头文件`{source}/Core/Memory/MemoryManager.hpp`, `<new>` ..
		 
本框架下的内存主要分为三大类：在程序生命周期内都会存在的资源(Asset)内存,只存在于场景(Scene)内的内存和只存在于单帧(Frame)内的内存，以及可随时分配的内存池(Pool).
             
使用前两类分配内存的时候遵循如下格式（以类型`T`和分配资源内存为例）：
```
 T *t = new (MemoryManager::instance ()->allocAsset (sizeof (T))) T ();
```

## Asset Management

在使用前必须包含以下头文件`{source}/Core/Asset/AssetManager.hpp`.
		 
本框架内建资源包括：图片`Image`, 动画`Animation`以及`XML`, 具体定义可在`{source}/Core/Asset/AssetTypes.hpp`中查看。
		 
在框架启动时会默认读取与游戏可执行文件在同一目录下的`asset.data`和`asset.data.index`并将其内储存的资源注册到资源注册表，资源通过全局唯一标识符`GUID`来进行唯一标识。

申请指向资源的指针的方式为（以`Image`为例）：
          
 ```
Image *img = (Image*) AssetManager::instance ()->queryAsset ("GuidOfImage");
```

生成资源文件的方式详看[Part 3][1]。

[1]: https://github.com/KidomMoc/YahahaEngine/wiki/Development#part-3-asset-data

## Render

在使用前必须包含以下头文件：`{source}/Core/Display/DisplayManager.hpp`.

可以通过如下方式获取窗口的大小：

```
u32 width = DisplayManager::instance ()->getWindowWidth ();
u32 height = DisplayManager::instance ()->getWindowHeight ();
```

可以通过如下方式在本帧缓冲区内绘制图像：

```
DisplayManager::instance ()->drawImg (img, x, y, scale); 
```

其中各参数的类型分别是：

```
img: Image*
x: i32
y: i32
scale: Vec2
```

分别表示要绘制的图像、中心点坐标及长宽上的缩放。

后绘制的图像会覆盖先前绘制的图像，如果是半透明像素会与先前的像素混合。

## User Input

在使用前必须包含以下头文件`{source}/Core/Event/InputManager.hpp`

可以通过如下方式查询该帧内某一个按键是否被按下或释放：

```
InputManager::instance ()->queryKeyPress   (key)
InputManager::instance ()->queryKeyRelease (key)
```

如果查询的按键是字母，则key为大写字母（如`'A'`）；其余特殊按键可以在文件`{source}/Core/Key.hpp`内查询。

## Event System

框架内建的事件类型可以在此文件中查看`{source}/Core/Event/EventManager.hpp`.

事件的监听者应该公开继承类`EventNameListener`，并实现其中名字不为`callback`的函数（该函数会在事件发生时被调用）。
        
如需扩展事件类型，应先在`{source}/Core/Event/EventManager.hpp`的枚举类`Event`下扩展一个事件名称并定义一个如下格式的类：

```
class EventNameListener : public EventListener
{
public:
    virtual void callback (void *param) override;
    virtual void func (parameter_list) = 0;
};
```

且`callback`函数应调用`func`函数。

监听该事件的类应继承自类`EventNameListener`，并实现`func`函数。

可以按如下格式将监听了某一事件的类的实例注册进事件注册表:

```
EventManager::instance ()->registerEvent (Event::EventName, 
    dynamic_cast<EventNameListener*> (instance));
```

可以按如下的格式触发某一事件：

```
EventManager::instance ()->fireEvent (EventName, param); 
```

注：参数`param`会被对应监听器的`callback`函数自行解读，应确保其指向的内容的格式与解读方式一致。

# Part 2: Logic Layer

逻辑层按照ECS系统设计，在逻辑层中可任意调用核心层内容。

## Entity

该部分不需要扩展，但应尽量使用`EntityHandle`而非`Entity`来进行处理。

## Componet

框架下没有内建任何组件，所有组件需用户自行扩展，所有扩展的组件类型应被添加到`{source}/Logic/Component/Component.hpp`中的枚举类`ComponentType`中。

所有的组件应公开继承自`Component`类，并在构造函数中以如下格式调用基类构造函数：

```
DerivedComponent (): Component (ComponentType::DERIVED_COMPONENT, e)
```

其中`e`的类型为`Entity`，表明该组件所属的实体

每一个自建组件都应该实现一个无参数的构造器、一个在参数列表中至少包含其所属实体的构造器，以及重载赋值操作符。
        
所有自建的组件都可直接实现在头文件中，并包含进`{scene}/Logic/Component/Component.cpp`中。

## System

框架下没有内建任何系统，所有系统需用户自行扩展，所有扩展的系统类型应被添加到`{source}/Logic/System/System.hpp`中的枚举类`SystemType`中。

所有自建系统必须公开继承自System类，并在构造函数中以如下格式调用基类构造函数：

```
DerivedSystem (): System (SystemType::DERIVED_SYSTEM)
```

每一个自建系统都应该重载基类的`void update (u16 deltaTime)`函数，如有需要还应重载`void init (World *w)`和`void exit ()`两个函数

在自建系统类的构造器中，应按如下格式添加该系统关心的组件类型：

```
mask.add ((u8) ComponentType::COMPONENT_NAME);
```
     
## World

每一个World相当于一个场景，每一个场景都以XML储存在数据文件asset.data中，其格式为；

```
<scene>
    <entity>
        <component ComponentType=component_type other_component_concerning_attrs />
		<component ... />
		...
	</entity>
	<entity>
		...
	</entity>
	...
</scene>
```

其中的值中，有双引号的为字符串，无双引号的是整数。

修改`{scene}/Logic/World/World.cpp`中以下三个`World`的成员函数：

```
void World::initComponentMgrs ();
void World::initSystems ();
void World::initEntities (XML::Node *root);
```

在注释标记处添加进合适的组件管理器/系统/组件的初始化代码。

组件管理器的初始化方式如下： 

```
_componentManagers[(u8) ComponentType::TYPE] =
    new (MemoryManager::instance ()->allocScene (sizeof (ComponentManager<DerivedComponent>)))
    ComponentManager<DerivedComponent> (true);
```

其中最后一行的bool类型参数表示该组件是否只能被实体单一持有。

系统的初始化方式如下：

```
DerivedSystem *sys = new
    (MemoryManager::instance ()->allocScene (sizeof (DerivedSystem)))
    DerivedSystem ();
_systems.append (sys);
```

系统的初始化顺序为每一帧内系统更新的顺序。

组件的初始化方式如下：

```
case (ComponentType::TYPE):
    get needed attrs from e
    DerivedComponent c (entity.entity, ...);
    entity.addComponent<DerivedComponent> (c);
    break;	
```

当场景结束时，所有系统的`exit`会被调用一遍，如果需要设置下一个场景， 应重载`exit`函数并在其中按照如下格式设置：

```
GUID *next = new
    (MemoryManager::instance ()->allocAsset (sizeof (GUID)))
	GUID ("NextSceneName");
_world->setNextScene (next);
```

如果有数据需要留到下一个场景，也应当重载函数`void exit ();`并按照如下格式设置数据： 

```
Type *data = new
    (MemoryManager::instance ()->allocAsset (sizeof (Type)))
	Type (...);
set data
AssetManager->registerAsset ("guid", data);   
```

并在需要取用该数据的系统内重载函数`void init (World *w)`，并按照如下格式取用：

```
Type *data = (Type*) AssetManager->queryAsset ("guid");
AssetManager->unregisterAsset ("guid");
do something...
MemoryManager::instance ()->freeAsset (data);
```

# Part 3: Asset Data

`.index`文件是`.data`文件的索引，其储存格式为JSON，具体格式为：

```
{
    ["uid", type, offset],
    ...
}
```

每一个数组代表一个需要被注册进资源注册表的资源。`type`对应文件`{source}/Core/Asset/AssetTypes.hpp`的`AssetType`，`offset`为该资源相对于整个资源文件开头的偏移量。

`.data`文件则是将序列化的资源直接输出到文件中，需将其中的指针处理为相对于整个资源文件开头偏移量。