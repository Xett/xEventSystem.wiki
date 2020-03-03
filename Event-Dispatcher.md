An event dispatcher is an object used by the event system to handle the creation of an event.

```c++
class EventDispatcher
{
   int event_id;
   int owner_object_id;
   std::list<void> callbacks;
public:
   EventDispatcher();
   EventDispatcher(EventSystem* event_system, int owner_object_id);
   EventDispatcher(EventSystem* event_system, int owner_object_id, int event_id);
   Event DispatchEvent();
   bool operator==(const EventDispatcher& a);
   int GetId();
   int GetOwnerId();
};
```