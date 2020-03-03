An event is a structure holding information about an event passed to a callback or member function.

```c++
class Event
{
public:
   Event();
   virtual void Process();
   bool operator==(const Event& a);
   int id; 
};
```