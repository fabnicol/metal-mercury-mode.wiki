## 1. Using metal-mercury-mode customized grep commands to reach Mercury code declarations

`metal-mercury-mode` by Matthew Carter is a much-improved version of the vanilla emacs package derived from prolog mode.
I have added a pack of 7 customized commands to facilitate code navigation to and from declarations while writing code. All commands apply to the current buffer only, as opposed to the companion [etags search commands](https://github.com/fabnicol/mercury-emacs/wiki), which may apply across files. Unlike `etags`, metal-mercury grep calls support overloading.  

## 2. Grep buffer navigation  

Once in a buffer, use:   

 `C-p / C-n`  to go up and down the buffer list of declarations (C is for the Ctrl control key).    
 `C-o`  to jump back from the declaration in the grep buffer to the original location, the cursor remaining in the grep buffer.    
 `RET`  to jump back from the grep buffer to the original location, moving the cursor out from the grep buffer.

As the buffers display full hyperlink paths, I sometimes scroll them left using (M is for the Alt key): 

`C-u 15 M-x scroll-left`    

If you have installed `Ido`or `Helm`, running the below commands can be achieved by entering `M-x` followed by a few distinctive letters, as for example `M-x mmad` to reach `M-x-metal-mercury-all-decls`.  
As development goes on, new declarations will be automatically added to existing grep buffers by striking `g` within them.

## 3. Use cases of the `metal-mercury grep` commands   

### `M-x-metal-mercury-all-decls` 

Lists all declarations in a renamed `*metal-mercury-declarations*` buffer in top-down order. 

![The *metal-mercury-types* buffer](https://github.com/fabnicol/metal-mercury-mode/blob/main/pics/wiki2-8.png)

### `M-x-metal-mercury-funcs`   

Lists all functions in a renamed `*metal-mercury-funcs*` buffer in top-down order.   

![The *metal-mercury-funcs* buffer](https://github.com/fabnicol/metal-mercury-mode/blob/main/pics/wiki2-3.png)   

### `M-x-metal-mercury-instances`   

Lists all typeclass instances in a renamed `*metal-mercury-instances*` buffer in top-down order. 

![The *metal-mercury-preds* buffer](https://github.com/fabnicol/metal-mercury-mode/blob/main/pics/wiki2-5.png)  

### `M-x-metal-mercury-pragmas`   

Lists all pragmas in a renamed `*grep*` buffer in top-down order.  

![The *metal-mercury-types* buffer](https://github.com/fabnicol/metal-mercury-mode/blob/main/pics/wiki2-7.png)

### `M-x-metal-mercury-preds`   

Lists all predicates in a renamed `*metal-mercury-preds*` buffer in top-down order.  
The example in the following screenshot below shows a case of predicate overloading adequately caught by `grep`.

![The *metal-mercury-preds* buffer](https://github.com/fabnicol/metal-mercury-mode/blob/main/pics/wiki2-4.png)    

### `M-x-metal-mercury-types`   

Lists all types in a renamed `*metal-mercury-types*` buffer in top-down order. 

![The *metal-mercury-types* buffer](https://github.com/fabnicol/metal-mercury-mode/blob/main/pics/wiki2-2.png)

### `M-x-metal-mercury-typeclasses`    

Lists all typeclasses in a renamed `*metal-mercury-typeclasses*` buffer in top-down order.   

![The *metal-mercury-typeclasses* buffer](https://github.com/fabnicol/metal-mercury-mode/blob/main/pics/wiki2-6.png)   




