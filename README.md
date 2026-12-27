<p align="center"><img src="docs/assets/banner.png" alt="revive.el: Backup copy of revive.el, which saves and restores Emacs sessions and window layouts" width="880"></p>
<p align="center"><strong>Backup copy of revive.el, which saves and restores Emacs sessions and window layouts</strong></p>
<p align="center"><a href="https://elispore.conao3.com/?q=repo:conao3/revive.el"><img src="https://img.shields.io/static/v1?label=elispore&amp;message=revive.el&amp;color=c96442" alt="Elispore"></a> <a href="https://github.com/conao3/revive.el/stargazers"><img src="https://img.shields.io/github/stars/conao3/revive.el?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#installation">Installation</a> | <a href="#usage">Usage</a> | <a href="#configuration">Configuration</a> | <a href="#license">License</a></p>
<h1>revive.el</h1>

Restarting Emacs closes open buffers, resets window splits, and drops point and mark positions across your workspace. `revive.el` records your current window layout, open buffers, point and mark locations, and selected variables to a file so you can restore the exact session later. This repository maintains a backup copy of HIROSE Yuuji's `revive.el` (legacy EUC-JP source).

## Installation

`revive.el` is distributed via Git rather than MELPA. Clone the repository, add it to `load-path`, and register the autoloads in your init file:

```shell
git clone https://github.com/conao3/revive.el.git ~/.emacs.d/site-lisp/revive.el
```

```elisp
(add-to-list 'load-path "~/.emacs.d/site-lisp/revive.el")
(autoload 'save-current-configuration "revive" "Save status" t)
(autoload 'resume "revive" "Resume Emacs" t)
(autoload 'wipe "revive" "Wipe Emacs" t)
```

## Usage

Run the interactive commands to save, restore, or clear your session state:

- `M-x save-current-configuration`: save the current window splits, buffers, points, marks, and configured variables.
- `M-x resume`: restore the saved window configuration and buffers.
- `M-x wipe`: kill all buffers and reset to a clean frame.

Pass a numeric prefix argument to manage multiple independent layout slots:

```text
C-u 1 M-x save-current-configuration   ; save to slot 1
C-u 1 M-x resume                       ; restore slot 1
```

Optional keybindings for quick access:

```elisp
(define-key ctl-x-map "S" #'save-current-configuration)
(define-key ctl-x-map "F" #'resume)
(define-key ctl-x-map "K" #'wipe)
```

## Configuration

Adjust the `defvar` settings below to control where configurations are stored and which buffers or variables are included:

```elisp
;; File used to persist saved layouts (default: "~/.revive.el")
(setq revive:configuration-file "~/.emacs.d/revive.el")

;; Regexp of buffer names to skip when saving
(setq revive:ignore-buffer-pattern "^ \\*")

;; Additional global and buffer-local variables to persist
(setq revive:save-variables-global-default
      '(truncate-partial-width-windows
        make-backup-files
        version-control
        visible-bell))

(setq revive:save-variables-local-default
      '(buffer-read-only
        truncate-lines
        fill-column))
```

## License

GPL-3.0. See [LICENSE](LICENSE) for the full text.
