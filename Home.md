## Using metal-mercury-mode customized grep commands for Mercury declarations

`metal-mercury-mode` by Matthew Carter is a much-improved version of the vanilla emacs package derived from prolog mode.
I have added a pack of 7 customize commands to facilitate code navigation to and from declarations while writing code. All commands apply to the current buffer only, as opposed to the companion [etags search commands](https://github.com/fabnicol/mercury-emacs/wiki), which may apply across files. 
Once in a buffer, use:   

 `C-p / C-n`  to go up and down the buffer list of declarations (C is for the Ctrl control key).    
 `C-o`  to jump to the declaration while remaining in it without visiting the file.    
 `RET`  to move from the buffer list to the file declaration.

As the buffers display full hyperlink paths, I sometimes scroll them left using (M is for the Alt key): 

`C-u 15 M-x scroll-left`    

### `M-x-metal-mercury-mode-all-decls` 

Lists all declarations in a renamed `*grep*` buffer in top-down order. 

### `M-x-metal-mercury-mode-types` 

Lists all types in a renamed `*grep*` buffer in top-down order. 

### `M-x-metal-mercury-mode-typeclasses` 

Lists all typeclasses in a renamed `*grep*` buffer in top-down order. 

### `M-x-metal-mercury-mode-funcs` 

Lists all functions in a renamed `*grep*` buffer in top-down order. 

### `M-x-metal-mercury-mode-preds` 

Lists all predicates in a renamed `*grep*` buffer in top-down order. 

### `M-x-metal-mercury-mode-instances` 

Lists all typeclass instances in a renamed `*grep*` buffer in top-down order. 

### `M-x-metal-mercury-mode-pragmas` 

Lists all pragmas in a renamed `*grep*` buffer in top-down order. 






