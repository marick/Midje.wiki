Midje-mode is a minor mode that adds onto SLIME. It aims to provide a tight feedback loop between writing tests ("facts") and the code that passes them. It tries to conserve your attention by putting facts, code, and output of the interpreter all in the same buffer.

[A video](http://github.com/marick/Midje/raw/master/videos/midje-mode.mov) 

Keys (see also C-h f midje-mode)

*    C-c ,
 
     Within a fact, this sends the fact to the REPL and inserts the results just above the fact.

     Within a defn, this compiles the defn and then rechecks the last-checked fact.

     
    (define-key map (kbd "C-c ,") 'midje-check-fact)
    (define-key map (kbd "C-c C-,") 'midje-check-fact-near-point)
    (define-key map (kbd "C-c C-.") 'midje-recheck-last-fact-checked)
    (define-key map (kbd "C-c k")   'midje-clear-comments)

    (define-key map (kbd "C-c f") 'midje-focus-on-this-fact)
    (define-key map (kbd "C-c h") 'midje-hide-all-facts)
    (define-key map (kbd "C-c s") 'midje-show-all-facts)

    (define-key map (kbd "C-c n") 'midje-next-fact)
    (define-key map (kbd "C-c p") 'midje-previous-fact)

    (define-key map (kbd "C-c u") 'midje-unfinished)



