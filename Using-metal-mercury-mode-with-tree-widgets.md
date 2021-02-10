 
All declarations are captured with a low rate of failure. Speedbar/Imenu tree nodes refer to declarations and others to definitions. Definitions are the first rules occurring in the file with the given predicate. Facts are not supported.   
     
All in all, a practical setup will use both `sr-speedbar` (or `imenu-list-minor-mode`), which is user-friendly but limited to either declarations or definitions, depending on the choice mode, and a [TAGS database](https://github.com/fabnicol/mercury-emacs/wiki) (with or without definitions) which will need some user input yet almost never misses declarations or definitions.      

Below is a screenshot displaying a use case of `sr-speedbar` with the new fork of [`metal-mercury-mode`](https://github.com/fabnicol/metal-mercury-mode/wiki):

![Helm in other window](https://github.com/fabnicol/mercury-emacs/blob/master/pics/wiki13.png)     