Here are some general comments that will be useful for your reports.

# Figures

+ They must convey a message and use the space available to put meaningful annotations.
+ Axes should be readable: increasing size, or fonts but make it easy to read.
+ Use `.pdf`/`.eps`/`.svg`/... (vector format) files for figures. When possible,
  directly use `.pdf` because other formats will be converted by LaTeX to PDF,
  which ultimately takes time.
+ Use captions when using `subfigure` for both your figure and your subfigures.
+ Captions must give the title and the key message of the figure.
  You should also add useful details for the reader.
+ Clearly indicate the units in the x and y labels.
+ When comparing one or more figures side-by-side, please use the same scale, otherwise
  comparison becomes very hard for the reader.

# English
 
+ Please avoid phrases like "we see that this looks better than that..."
  or "this more/less/longer/...".
  This is not precise, so this should be avoided. Provide values and quantitative details.
+ Please use formal English (*does not* instead of *don't*, etc.)
+ Do not use fancy words and too long sentences,
  prefer to use simple words that are clear and unambiguous.
+ If you use some acronym (e.g., BER), you should first declare it in full letters,
  and put the acronym in parentheses right next to it.
  E.g., *the bit error rate (BER) is a very useful metric*.

# Other Tips

+ Use a special $\LaTeX$ environments (like `lstlisting` or `minted`) to display code,
  and remove useless code comments that take extra space
+ Use `siunitx` package to write units or quantities (like dB, meters, etc.),
  it helps keeping things look the same across your report