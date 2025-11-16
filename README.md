Microsoft Windows [version 10.0.22621.4317]
(c) Microsoft Corporation. Tous droits réservés.

C:\Users\EMMANUEL>mkdir learn_git
Un sous-répertoire ou un fichier learn_git existe déjà.

C:\Users\EMMANUEL>cd learn_git

C:\Users\EMMANUEL\learn_git>cd
C:\Users\EMMANUEL\learn_git

C:\Users\EMMANUEL\learn_git>dir
 Le volume dans le lecteur C n’a pas de nom.
 Le numéro de série du volume est 2C0E-47FC

 Répertoire de C:\Users\EMMANUEL\learn_git

16/11/2025  11:37    <DIR>          .
16/11/2025  11:31    <DIR>          ..
16/11/2025  11:34                 0 fourth.txt
16/11/2025  10:30    <DIR>          learn_git
               1 fichier(s)                0 octets
               3 Rép(s)  95 821 078 528 octets libres

C:\Users\EMMANUEL\learn_git>type nul > third.txt

C:\Users\EMMANUEL\learn_git>git init
Reinitialized existing Git repository in C:/Users/EMMANUEL/learn_git/.git/

C:\Users\EMMANUEL\learn_git>git add third.txt

C:\Users\EMMANUEL\learn_git>git log
commit 8fd7b761ac3b9a43a884d6b85c17c8a2330e8e3f (HEAD -> master)
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:38:33 2025 +0000

    removing third.txt

commit aa6f93f431fed2e52201876468662c72023058df
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:36:53 2025 +0000

    adding fourth.txt

commit 77b29e07a4cfff76b626a77726b133a9647b8d76
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:30:36 2025 +0000

    adding third.txt

C:\Users\EMMANUEL\learn_git>dir fourth.txt
 Le volume dans le lecteur C n’a pas de nom.
 Le numéro de série du volume est 2C0E-47FC

 Répertoire de C:\Users\EMMANUEL\learn_git

16/11/2025  11:34                 0 fourth.txt
               1 fichier(s)                0 octets
               0 Rép(s)  95 807 873 024 octets libres

C:\Users\EMMANUEL\learn_git>git add fourth.txt

C:\Users\EMMANUEL\learn_git>git commit -m "adding fourth.txt"
[master 184ddc4] adding fourth.txt
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 third.txt

C:\Users\EMMANUEL\learn_git>git rm third.txt
rm 'third.txt'

C:\Users\EMMANUEL\learn_git>git add .

C:\Users\EMMANUEL\learn_git>git commit -m "removing third.txt"
[master b1f90b1] removing third.txt
 1 file changed, 0 insertions(+), 0 deletions(-)
 delete mode 100644 third.txt

C:\Users\EMMANUEL\learn_git>git log
commit b1f90b13a3184828e1ffbb167011dcf0286f3f24 (HEAD -> master)
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 12:35:38 2025 +0000

    removing third.txt

commit 184ddc418ab03b6d943e5a164d8c3c0a8f0378a8
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 12:35:19 2025 +0000

    adding fourth.txt

commit 8fd7b761ac3b9a43a884d6b85c17c8a2330e8e3f
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:38:33 2025 +0000

    removing third.txt

commit aa6f93f431fed2e52201876468662c72023058df
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:36:53 2025 +0000

    adding fourth.txt

commit 77b29e07a4cfff76b626a77726b133a9647b8d76
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:30:36 2025 +0000

    adding third.txt
...skipping...
commit b1f90b13a3184828e1ffbb167011dcf0286f3f24 (HEAD -> master)
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 12:35:38 2025 +0000

    removing third.txt

commit 184ddc418ab03b6d943e5a164d8c3c0a8f0378a8
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 12:35:19 2025 +0000

    adding fourth.txt

commit 8fd7b761ac3b9a43a884d6b85c17c8a2330e8e3f
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:38:33 2025 +0000

    removing third.txt

commit aa6f93f431fed2e52201876468662c72023058df
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:36:53 2025 +0000

    adding fourth.txt

commit 77b29e07a4cfff76b626a77726b133a9647b8d76
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:30:36 2025 +0000

    adding third.txt
set mark: ...skipping...
commit b1f90b13a3184828e1ffbb167011dcf0286f3f24 (HEAD -> master)
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 12:35:38 2025 +0000

    removing third.txt

commit 184ddc418ab03b6d943e5a164d8c3c0a8f0378a8
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 12:35:19 2025 +0000

    adding fourth.txt

commit 8fd7b761ac3b9a43a884d6b85c17c8a2330e8e3f
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:38:33 2025 +0000

    removing third.txt

commit aa6f93f431fed2e52201876468662c72023058df
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:36:53 2025 +0000

    adding fourth.txt

commit 77b29e07a4cfff76b626a77726b133a9647b8d76
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:30:36 2025 +0000

    adding third.txt
...skipping...
commit b1f90b13a3184828e1ffbb167011dcf0286f3f24 (HEAD -> master)
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 12:35:38 2025 +0000

    removing third.txt

commit 184ddc418ab03b6d943e5a164d8c3c0a8f0378a8
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 12:35:19 2025 +0000

    adding fourth.txt

commit 8fd7b761ac3b9a43a884d6b85c17c8a2330e8e3f
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:38:33 2025 +0000

    removing third.txt

commit aa6f93f431fed2e52201876468662c72023058df
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:36:53 2025 +0000

    adding fourth.txt

commit 77b29e07a4cfff76b626a77726b133a9647b8d76
Author: Gahi <emmanuelgahi97@gmail.com>
Date:   Sun Nov 16 11:30:36 2025 +0000

    adding third.txt
...skipping...

                   SUMMARY OF LESS COMMANDS

      Commands marked with * may be preceded by a number, N.
      Notes in parentheses indicate the behavior if N is given.
      A key preceded by a caret indicates the Ctrl key; thus ^K is ctrl-K.

  h  H                 Display this help.
  q  :q  Q  :Q  ZZ     Exit.
 ---------------------------------------------------------------------------

                           MOVING

  e  ^E  j  ^N  CR  *  Forward  one line   (or N lines).
  y  ^Y  k  ^K  ^P  *  Backward one line   (or N lines).
  ESC-j             *  Forward  one file line (or N file lines).
  ESC-k             *  Backward one file line (or N file lines).
  f  ^F  ^V  SPACE  *  Forward  one window (or N lines).
  b  ^B  ESC-v      *  Backward one window (or N lines).
  z                 *  Forward  one window (and set window to N).
  w                 *  Backward one window (and set window to N).
  ESC-SPACE         *  Forward  one window, but don't stop at end-of-file.
  ESC-b             *  Backward one window, but don't stop at beginning-of-file.
  d  ^D             *  Forward  one half-window (and set half-window to N).
  u  ^U             *  Backward one half-window (and set half-window to N).
  ESC-)  RightArrow *  Right one half screen width (or N positions).
  ESC-(  LeftArrow  *  Left  one half screen width (or N positions).
  ESC-}  ^RightArrow   Right to last column displayed.
  ESC-{  ^LeftArrow    Left  to first column.
...skipping...

                   SUMMARY OF LESS COMMANDS

      Commands marked with * may be preceded by a number, N.
      Notes in parentheses indicate the behavior if N is given.
      A key preceded by a caret indicates the Ctrl key; thus ^K is ctrl-K.

  h  H                 Display this help.
  q  :q  Q  :Q  ZZ     Exit.
 ---------------------------------------------------------------------------

                           MOVING

  e  ^E  j  ^N  CR  *  Forward  one line   (or N lines).
  y  ^Y  k  ^K  ^P  *  Backward one line   (or N lines).
  ESC-j             *  Forward  one file line (or N file lines).
  ESC-k             *  Backward one file line (or N file lines).
  f  ^F  ^V  SPACE  *  Forward  one window (or N lines).
  b  ^B  ESC-v      *  Backward one window (or N lines).
  z                 *  Forward  one window (and set window to N).
  w                 *  Backward one window (and set window to N).
  ESC-SPACE         *  Forward  one window, but don't stop at end-of-file.
  ESC-b             *  Backward one window, but don't stop at beginning-of-file.
  d  ^D             *  Forward  one half-window (and set half-window to N).
  u  ^U             *  Backward one half-window (and set half-window to N).
  ESC-)  RightArrow *  Right one half screen width (or N positions).
  ESC-(  LeftArrow  *  Left  one half screen width (or N positions).
  ESC-}  ^RightArrow   Right to last column displayed.
  ESC-{  ^LeftArrow    Left  to first column.
  F                    Forward forever; like "tail -f".
  ESC-F                Like F but stop when search pattern is found.
  r  ^R  ^L            Repaint screen.
  R                    Repaint screen, discarding buffered input.
        ---------------------------------------------------
        Default "window" is the screen height.
        Default "half-window" is half of the screen height.
 ---------------------------------------------------------------------------

                          SEARCHING

  /pattern          *  Search forward for (N-th) matching line.
  ?pattern          *  Search backward for (N-th) matching line.
  n                 *  Repeat previous search (for N-th occurrence).
  N                 *  Repeat previous search in reverse direction.
  ESC-n             *  Repeat previous search, spanning files.
  ESC-N             *  Repeat previous search, reverse dir. & spanning files.
  ^O^N  ^On         *  Search forward for (N-th) OSC8 hyperlink.
  ^O^P  ^Op         *  Search backward for (N-th) OSC8 hyperlink.
  ^O^L  ^Ol            Jump to the currently selected OSC8 hyperlink.
  ESC-u                Undo (toggle) search highlighting.
  ESC-U                Clear search highlighting.
  &pattern          *  Display only matching lines.
        ---------------------------------------------------
                Search is case-sensitive unless changed with -i or -I.
        A search pattern may begin with one or more of:
        ^N or !  Search for NON-matching lines.
        ^E or *  Search multiple files (pass thru END OF FILE).
        ^F or @  Start search at FIRST file (for /) or last file (for ?).

                   SUMMARY OF LESS COMMANDS

      Commands marked with * may be preceded by a number, N.
      Notes in parentheses indicate the behavior if N is given.
      A key preceded by a caret indicates the Ctrl key; thus ^K is ctrl-K.

  h  H                 Display this help.
  q  :q  Q  :Q  ZZ     Exit.
 ---------------------------------------------------------------------------

                           MOVING

  e  ^E  j  ^N  CR  *  Forward  one line   (or N lines).
  y  ^Y  k  ^K  ^P  *  Backward one line   (or N lines).
  ESC-j             *  Forward  one file line (or N file lines).
  ESC-k             *  Backward one file line (or N file lines).
  f  ^F  ^V  SPACE  *  Forward  one window (or N lines).
  b  ^B  ESC-v      *  Backward one window (or N lines).
  z                 *  Forward  one window (and set window to N).
  w                 *  Backward one window (and set window to N).
  ESC-SPACE         *  Forward  one window, but don't stop at end-of-file.
  ESC-b             *  Backward one window, but don't stop at beginning-of-file.
  d  ^D             *  Forward  one half-window (and set half-window to N).
  u  ^U             *  Backward one half-window (and set half-window to N).
  ESC-)  RightArrow *  Right one half screen width (or N positions).
  ESC-(  LeftArrow  *  Left  one half screen width (or N positions).
  ESC-}  ^RightArrow   Right to last column displayed.
  ESC-{  ^LeftArrow    Left  to first column.
HELP -- Press RETURN for more, or q when done
