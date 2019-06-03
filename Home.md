Welcome to the CCPi-Framework wiki!

## Machine precision

Some calculations should return the same value but are different. This may depend on the type of the arrays.
See https://github.com/vais-ral/CCPi-Framework/pull/273 and https://github.com/vais-ral/CCPi-Framework/issues/292

## Docstring conventions

Python Docstrings are written in [restructured text](http://docutils.sourceforge.net/docs/ref/rst/restructuredtext.html). Normally main elements we would use are in the example below

```python

def function(arg1, arg2):
    '''Use the first line to describe what the function/class does

    Leave an empty line and give more details if possible. Add cool LaTeX math as
    .. math::
      
      f(x) = c*||A*x-b||_2^2
    
    You can use lists as
      + this
      + is a
      + unordered list

    If the function has parameters add the reason of the parameter and values as:

    :params: :code:`arg1`: say something about the parameter
    :params: :code:`arg2`: as above
    '''
    pass

```