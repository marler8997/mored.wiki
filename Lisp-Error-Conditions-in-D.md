Lisp Error Conditions and Restarts can be read about here: http://www.gigamonkeys.com/book/beyond-exception-handling-conditions-and-restarts.html, however, it's a long article and not required to understand this information.

Lisp takes a unique approach to exceptions and error handling.  The article talks about functions as being black boxes whose inner workings are hidden from the parent and children functions.  


Lisp Conditions can also be done in D without any change to the language.  In Lisp, when a condition is "signaled", control flow goes to the signal handler.  The signal handler searches up the stack to find any condition handlers matching the condition that was signaled.  The advantage to this approach is that the condition handlers are tied to the life of the function they are created in so they don't need to be cleaned up and managed.  Accomplishing the same thing in D would require some stack magic that would likely break existing code and inter-operability with other languages.  This would require changes to the compiler and the runtime and would introduce a whole slew of bugs that are complex to debug.  To avoid this, instead of creating some sort of "stack magic" format so that the condition handlers can be found on the stack simply by reading it, we can create a managed list of condition handlers.  The condition handlers can still be on the stack, but instead of finding them by analyzing the stack, they can be added to a managed list at runtime.  The disadvantage of this is that conditions handlers will need to be removed from the list.  Fortunately, D has the perfect solution to this known as the `scope' construct.  For now, a function/macro/mixin could be written that automatically adds the condition handler to the managed list, and then writes in the scope(exit) to remove it from the list.  In the future a new construct could be added to the language such as `handle` that would do this as well.

So what does this managed condition handler list look like.  I propose it be a linked list.

```D
struct ConditionHandlerNode
{
    ConditionHandler handler;
    ConditionHandlerNode* next;
}
ConditionHandlerNode* topOfHandlerStack;
void pushHandler(ConditionHandlerNode* node)
in
{
    assert(node.handler !is null);
    assert(node.isHigherOnStackThan(topOfHandlerStack)); // Ensure stack integrity
}
body
{
    node.next = topOfHandlerStack;
    topOfHandlerStack= node;
}
void popHandler(ConditionHandlerNode* node)
in
{
    assert(topOfHandlerStack== node);
}
body
{
    topOfHandlerStack = node.next;
}
```

This code shows how the ConditionHandler stack could be managed but what does the ConditionHandler type look like?
