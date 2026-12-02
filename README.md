# IADICO
## Internet Archive-based DIachronic COrpus for Document- and Timeline-oriented Studies

We introduce **IADICO** (Internet Archive-based DIachronic COrpus), a novel corpus for timeline-based and document-aware NLP studies. Some NLP applications, such as automatic term processing, target elements that belong to documents rather than to textual corpora regarded as linguistic samples. Nevertheless, datasets that provide documents in a wide range of topics and domains with systematic document information are scarce. This motivated us to develop IADICO. A key characteristic of IADICO compared to existing datasets is that it provides collections of English textual documents with time stamps and other document information in 29 domains. 
IADICO uses Internet Archive, which offers a large amount of multimedia documents with metadata including time stamps. It also allows a dynamic keyword search and is convenient to create tailored datasets for specific research. 
In this paper, we first describe the creation of IADICO. As a use case, we analyze technical terms in IADICO from a chronological point of view based on document types, such as books, journals, newspapers or magazines.


- The **paper** can be found [here](coming soon)

- The **web interface** can be found [here](coming soon)

When citing **IADICO** in academic papers and theses, please use the following BibTeX entry:
```
@InProceedings{iadico,
  author = {Amir Hazem and Rei Miyata and kyo Kageura},
  title = "{IADICO: Internet Archive-based DIachronic COrpus for Document- and Timeline-oriented Studies}",
  booktitle = {The 28th International Conference on Asia-Pacific Digital Libraries (ICADL 2026), September 2-4, 2026, Proceedings},
  year = {2026},
  month = {December 2-4},
  address = {Khon Kaen, Thailand.}
  }
```

# Manual Download from Internet Archive

To download the Astronomy corpus for instance, run the following command:

wget -r -H -nc -np -nH --cut-dirs=1 -A .txt -e robots=off -l1 -i ../astronomy.txt -B 'http://archive.org/download/'

You can find the astronomy.txt list of document identifiers in the ./data/ids/astronomy.txt 

# List of datasets

\begin{table}[t!]
    \setlength{\tabcolsep}{0.14cm}
    \renewcommand{\arraystretch}{1.5} 
   \scriptsize
    \centering
      \caption{List of the 29 domains of IADICO (Downloaded on 18 Feb 2026).}
    \begin{tabular}{|c|l|r|r||c|l|r|r|}
     
               
            \hline  
         \textbf{No}   &\textbf{Domain}       &     \multicolumn{1}{c}{\textbf{\#Texts}} & \multicolumn{1}{c|}{\textbf{En}}&  \multicolumn{1}{|c|}{\textbf{No}}   &\textbf{Domain}       &     \multicolumn{1}{c}{\textbf{\#Texts}} & \multicolumn{1}{c|}{\textbf{En}}  \\
            \hline
          1   & AI                & 16,718  & 16,626  & 16 & Instrum Eng &  3,411  & 3,280\\ 
          2   & Agriculture       & 497,635 & 487,345 & 17 & Criminal Law               &  35,186  & 
32,766\\ 
          3   & Architecture      & 73,968  & 72,908  & 18 & Library Sci   & 229,588 & 182,704\\  
          4   & Astronomy         &  21,628 & 21,291  & 19 & Mathematics       & 219,304   & 123,675\\   
          5   & Botany            &  41,603 & 40,305  & 20 & Mecha Eng     & 37,954   & 36,839 \\
          6   & Chemistry         &  81,019 & 80,646  & 21 & Medicine         & 227,484   &189,735 \\
          7   & Civil Engineering &  29,313 & 28,969  & 22 & Meteorology      & 19,373   &18,293 \\
          8   & Computer Science  &  38,015 & 37,977  & 23 & NLP              &  3,198   &2,579 \\
          9   & Christian Studies &  3,654  & 3,645   & 24 & Nuclear Eng       & 7,364   & 6,799 \\
         10   & Dentistry         &  11,846 & 11,821  & 25 & Oceanology        &  66  & 57 \\
         11   & Earth Science     &  15,645 & 15,631  & 26 & Physics           &   231,328  & 137,233\\
         12   & Economics         & 275,237 & 275,018 & 27    &Psychology        & 95,518   & 86,271\\
         13   & Elec Engineering     & 39,673  & 39,606 & 28    &Seismology        &   2,244 &2,060 \\
         14   &Genetics          &  17,088 & 16,990  & 29    &Zoology   & 44,682   & 27,240\\
         15   &Geography         &  47,224  & 46,378 & -&- &- & -\\

            
            \hline
            
    \end{tabular}
  
    \label{iadico_multidomain_info}
\end{table}
