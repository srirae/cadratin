Standard stdio.h headers do not wxist because nobody has written the printf

'<stdint.h>' gives exact-width integer types like uint8_t (0 to 255) and uint64_t (0 to 18 quintillion)

'<stddef.h>' gives size_t which acts like a magic measuing tape that stretches the code to match the exact length of the thing. On a 64 bit CPU it becomes a 64 bit counter, one a tiny 16 bit chip it shrinks to 16 bits.. The NULL just translates to House #0 (void*)0 address which is reserved to mean "nowhere"

The pixel area: The monitor or screen has millions of tiny light bulbs: a RED, GREEN, BLUE bulb. To control the brightness of each colored bulb, you graphics gives you 32 bit pillbox brightness from 0 being completly off to 255 = blindingly bright.
To control the brightness of each colored bulb, your graphics card gives you a 32-bit pillbox with 4 tiny compartments in a row where it can hold uint8_t(8-bit) and glue all 4 together to hit the uint32_t together. If you mix the brightness and the colors together and play around with the numbers you can show other colors.

When Limine Sets up the light linear framebuffer. It reserves a contiguous region of video RAM and hands your kernel the starting memory address, which is (fb->address). The display controller hardware continously scans this memory buffer 60+ times per second and converts those bits into electrical signals for your monitors.
The refresh rate can be 60Hz, 144Hz, and 240Hz which will get things more realistic and smoother
