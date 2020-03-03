The event system is the main parent object.
```c++
class EventSystem
{
   std::map<int, EventDispatcher*> event_dispatchers;
   std::list<Event> event_queue;
   std::list<std::thread> threads;
public:
   EventSystem();
   void CallEvent(int event_id);
   void AddEvent(EventDispatcher* event_dispatcher);
   void RemoveEvent(EventDispatcher* event_dispatcher);
   void Bind(int event_id, void* callback_function);
   void Unbind(int event_id, void* callback_function);
   void ProcessQueue();
   void ProcessAll();
   void Yield();
   void YieldAll();
   void ProcessAllAndYieldAll();
   std::thread CreateThread(void* callback_function, Event event);
};
```