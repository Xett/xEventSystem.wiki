The event system is the main parent object.
```c++
class EventSystem
{
   std::list<Event> event_queue;
   std::map<int, EventDispatcher*> events;
   std::list<std::thread> threads;
public:
   EventSystem();
   void AddEvent();
   void RemoveEvent();
   void Bind();
   void Unbind();
   void CallEvent(int event_id);
   void ProcessQueue();
   void ProcessAll();
   void Yield();
   void YieldAll();
   void ProcessAllAndYieldAll();
   template<class EventClass> std::thread CreateThread(EventClass& event);
};
```