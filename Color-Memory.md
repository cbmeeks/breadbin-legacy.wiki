| Colors | Location |
|:--------------------|:-----:|
| Border Color | D020
| Background Color | D021
| MultiColor 1 | D022
| MultiColor 2 | D023
| MultiColor Mode | D016

## Enable MultiColor Mode

    LDA $D016
    ORA #16
    STA $D016

