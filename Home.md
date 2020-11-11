# Basic ideas

OxygenFlow logic is based on two main types: **Context** structure which holds flow state and **FlowStep** function type which takes Context instance as input and returns a (new) Context instance as output, doing some useful actions in between:

`public delegate Context FlowStep(Context context);`

So flow could be imagined something like this: Initial Context -> Step1 -> Context2 -> Step2 -> Context3 ->... -> Final Context

Context holds 4 objects (maybe nulls): 
* Selenium driver instance - created as first step in any flow and used in subsequent steps to call Selenium functions
* Selenium remote web element (if any) retrieved by the Selenium driver instance at some step
* Collection of Selenium remote web elements (if any) retrieved by the Selenium driver instance at some step
* Problem cause object - Selenium driver exception, custom string etc in the case of failing flow step

The crux of the whole flow is the Context Bind function. Those familiar with functional programming can recognize features of Maybe/Either/State monads here. By definition:
```
public Context Bind(FlowStep step)
{
    if (this.HasProblem) return this; // short-circuit problems

    if (step == null) return NewProblem($"{nameof(Bind)}: NULL argument: {nameof(step)}");

    try
    {
        return step(this);
    }
    catch (Exception x)
    {
        return NewProblem(x);
    }
}
```
This is the place where flow steps get actually executed, wrapped inside try-catch block. In case an exception is thrown inside a step the code execution control remains in the flow, but remaining steps are bypassed (see first line of the function) - the flow gets "short circuited" - and returns the context produced by the failed step. 

Hence unit test code will not create flow sequence by calling "step" functions passing Context as argument, but vice-versa, passing "step" functions as arguments to Context.Bind().






