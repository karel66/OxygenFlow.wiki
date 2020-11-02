# Basic ideas

The Flow is based on two types: Context structure which contains flow state and the FlowStep function which takes a Context instance as input and returns a (new) Context instance as output (doing some useful actions in between):

`public delegate Flow.Context FlowStep(Flow.Context context);`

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
This is the place where flow steps get actually executed, wrapped inside try-catch block, in case no problems have occurred. Otherwise the remaining steps are bypassed on first line of the function - the flow gets "short circuited" - and returns the context produced by failed step. So unit test code will not create a flow by calling FlowStep functions passing Context as argument, but vice-versa, calling Context.Bind() and passing FlowStep functions as arguments.






