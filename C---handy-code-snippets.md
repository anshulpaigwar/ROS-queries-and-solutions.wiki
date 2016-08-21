## Producing random float from negative to positive range?

```cpp
#include <math.h>
#include <stdlib.h>
#include <stdio.h>
float RandomNumber(float Min, float Max)
{
    return ((float(rand()) / float(RAND_MAX)) * (Max - Min)) + Min;
}
```