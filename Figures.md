### Figure
---
**Input:**
```latex
\begin{figure}[H]                               %H to display it exactly where its in the code
    \center                                     %centers image
    \includegraphics[scale = 0.3]{Logo}         %image in 'pictures' directory, scaled down to 30%
    \caption{caption}                           %will be the caption of the image
    \label{fig:Logo}                            %used to reference figure in text
\end{figure}
\noindent                                       %to remove indentation after figure
```
**Output:**

![figure-image](https://user-images.githubusercontent.com/47224024/98449863-dbd4b400-2137-11eb-8dfb-97e32a30c0d1.png)