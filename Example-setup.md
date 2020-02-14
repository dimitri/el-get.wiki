<h1>El-Get</h1>

<p>Of course, my emacs setup is managed in a private 
<code>git</code> repository. Some
people on 
<code>#emacs</code> are using 
<a href="https://web.archive.org/web/20170426151734/http://www.kernel.org/pub/software/scm/git/docs/git-submodule.html">git submodules</a> (or was it straight 
<em>import</em>) for
managing external repositories in there, but all I can say is that I frown
on this idea. I want an easy canonical list of packages I depend on to run
emacs, and I want this documentation to be usable as-is. Enters 
<a href="https://www.emacswiki.org/emacs/el-get">El-Get</a>!
</p>
<p>So now my setup looks like this:
</p>

```emacs-lisp
(require 'el-get)
(add-to-list 'el-get-recipe-path "~/dev/emacs/el-get/recipes")
(setq el-get-verbose t)

;; personal recipes
(setq el-get-sources
      '((:name el-get :branch "master")

	(:name magit
	       :before (global-set-key (kbd "C-x C-z") 'magit-status))

	(:name expand-region
	       :before (global-set-key (kbd "C-@") 'er/expand-region))

	(:name descbinds-anything
	       :after (progn
			(descbinds-anything-install)
			(global-set-key (kbd "C-h b") 'descbinds-anything)))

	(:name goto-last-change
	       :before (global-set-key (kbd "C-x C-/") 'goto-last-change))))

;; my packages
(setq dim-packages
      (append
       ;; list of packages we use straight from official recipes
       '(gnus bbdb switch-window vkill google-maps pgdevenv-el
	      mbsync asciidoc smex geiser xcscope multiple-cursors
	      anything descbinds-anything pcmpl-git magit-view-file
	      emacs-goodies-el sicp auto-dictionnary keywiz pandoc-mode
	      pgsql-linum-format psvn rect-mark crontab-mode icomplete+
	      php-mode-improved rainbow-delimiters muse deft dpans2texi
	      markdown-mode color-theme-solarized protobuf-mode paredit)

       (mapcar 'el-get-as-symbol (mapcar 'el-get-source-name el-get-sources))))

(el-get 'sync dim-packages)
```
<p>So now you have a pretty good documentation of the packages you want
installed, where to get them, and how to install them. For the 
<em>advanced</em>
methods (such as 
<code>elpa</code> or 
<code>apt-get</code>), you basically just need the package
name. When relying on a bare 
<code>git</code> repository, you need to give some more
information, such as the 
<code>URL</code> to 
<em>clone</em> and the 
<code>build</code> steps if any. Then also
what 
<em>features</em> to 
<code>require</code> and maybe where to find the 
<em>texinfo</em> documentation
of the package, for automatic inclusion into your local 
<em>Info</em> menu.
</p><p>The good news is that not only you now have a solid readable description of
all that in a central place, but this very description is all 
<code>(el-get)</code> needs
to do its magic. This command will check that each and every package is
installed on your system (in 
<code>el-get-dir</code>) and if that's not the case, it will
actually install it. Then, it will 
<code>init</code> the packages: that means caring
about the 
<code>load-path</code>, the 
<code>Info-directory-list</code> (and 
<em>dir</em> texinfo menu building)
the 
<em>loading</em> of the 
<code>emacs-lisp</code> files, and finally it will 
<code>require</code> the
<em>features</em>.
</p>
  