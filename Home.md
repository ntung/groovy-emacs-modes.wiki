Welcome to the groovy-emacs-modes wiki!

# Set up this mode for emacs

`(add-to-list 'load-path "/homes/tnguyen/.emacs.d/modes/groovy-emacs-modes")`
`;;; use groovy-mode when file ends in .groovy or has #!/bin/groovy at start`
`(autoload 'groovy-mode "groovy-mode" "Groovy editing mode." t)`
`(add-to-list 'auto-mode-alist '("\.groovy$" . groovy-mode))`
`(add-to-list 'interpreter-mode-alist '("groovy" . groovy-mode))`