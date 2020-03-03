An event dispatcher is an object used by the event system to handle the creation of an event.

```c++
class EventDispatcher
{
   int event_id;
   int owner_id;
   std::list<void> callbacks;
public:
   EventDispatcher();
   EventDispatcher(int owner_id);
   EventDispatcher(int owner_id, int event_id);
   void Create(int owner_id);
   void Create(int owner_id, int event_id);
   bool operator==(const EventDispatcher& a);
   int GetId();
   int GetOwnerId();
   std::list<void>* GetCallbacks();
   Event DispatchEvent();
};
```