# Maximum-in-array
#include <iostream>
#include <stdio.h>


int main() {

    int heights[] = {160, 179, 135, 170, 150, 210, 189, 168};

    int max = 0;

    for (int i=0; i<sizeof(heights) / sizeof(*heights); i++) {
        if (heights[i] > max) {
            max = heights[i];
        }
    }

    printf("Maximum is %d", max);

    return 0;
}
