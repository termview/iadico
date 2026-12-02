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
