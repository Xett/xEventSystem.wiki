An event dispatcher is an object used by the event system to handle the creation of an event.

```c++
class EventDispatcher
{
   int id;
   std::list<int> children_ids;
public:
   EventDispatcher();
   EventDispatcher(EventSystem* event_system);
   EventDispatcher(EventSystem* event_system, int id);
   Event DispatchEvent();
   bool operator==(const EventDispatcher& a);
   int GetId();
   std::list<int>* GetChildrenIds();
   EventSystem* event_system;
};
```