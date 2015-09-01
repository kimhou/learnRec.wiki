# Unity3D学习记录

### Instance实现方法
```C#
public static EventManager instance
{
     get
     {
          if(!eventManager)
           {
               eventManager = FindObjectOfType(typeof(EventManager)) as EventManager;
               if(!event)
               {
               Debug.Log();
               }else
               {
               eventManager.init();
               }
            }
          return eventManager;
     }
}
```