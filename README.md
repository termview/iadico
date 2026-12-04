# IADICO
## Internet Archive-based DIachronic COrpus for Document- and Timeline-oriented Studies

We introduce **IADICO** (Internet Archive-based DIachronic COrpus), a novel corpus for timeline-based and document-aware NLP studies. Some NLP applications, such as automatic term processing, target elements that belong to documents rather than to textual corpora regarded as linguistic samples. Nevertheless, datasets that provide documents in a wide range of topics and domains with systematic document information are scarce. This motivated us to develop IADICO. A key characteristic of IADICO compared to existing datasets is that it provides collections of English textual documents with time stamps and other document information in 29 domains. 
IADICO uses Internet Archive, which offers a large amount of multimedia documents with metadata including time stamps. It also allows a dynamic keyword search and is convenient to create tailored datasets for specific research. 
In this paper, we first describe the creation of IADICO. As a use case, we analyze technical terms in IADICO from a chronological point of view based on document types, such as books, journals, newspapers or magazines.

> [!NOTE]
> - The **paper** can be found [here](coming soon)
> 
> - The **web interface** can be found [here](coming soon)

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

# List of the 29 domains of IADICO (Downloaded on 18 Feb 2026)
|  No |  Domain           | Texts  | En       | Download  |
| :---|     :---          |   :--- | :---     | :---               |
| 1   | Artificial Intelligence                | 16,718  | 16,626  |[Itemlist](https://drive.google.com/file/d/1MjUNLi-4_aaVvFPUtcBWalNFd5dO8-GU/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 2   | Agriculture       | 497,635 | 487,345 |[Itemlist](https://drive.google.com/file/d/1ZukprqZa3QVKtnGo960gmhXn3lc5iZSg/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 3   | Architecture      | 73,968  | 72,908  |[Itemlist](https://drive.google.com/file/d/1KTtc5Eiv2oAc0H8qdEeHhVk5MhrWWZpa/view?usp=sharing) [Corpus]() [Embeddings]()|
| 4   | Astronomy         |  21,628 | 21,291  |[Itemlist]() [Corpus]() [Embeddings]()           |
| 5   | Botany            |  41,603 | 40,305  |[Itemlist](https://drive.google.com/file/d/1tTuLqOuFZiJKZIZ8wZGSp8hmU9GN2Xeq/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 6   | Chemistry         |  81,019 | 80,646  |[Itemlist](https://drive.google.com/file/d/1L9aC9E23waHbQ716nVyWHhyHnEn02wZY/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 7   | Civil Engineering |  29,313 | 28,969  |[Itemlist](https://drive.google.com/file/d/1qJPIKktKiJdK0Zu4zpicbcyoLSsCcN5c/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 8   | Computer Science  |  38,015 | 37,977  |[Itemlist](https://drive.google.com/file/d/1QQHOXkQcs7GmeNsiGxFPCk9lZIhEGceC/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 9   | Christian Studies |  3,654  | 3,645   |[Itemlist](https://drive.google.com/file/d/1ucpIekj5l4Jejz_gnpRhP9Cfg8khiDiz/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 10  | Dentistry         |  11,846 | 11,821  |[Itemlist]() [Corpus]() [Embeddings]()           |
| 11  | Earth Science     |  15,645 | 15,631  |[Itemlist]() [Corpus]() [Embeddings]()           |
| 12  | Economics         | 275,237 | 275,018 |[Itemlist](https://drive.google.com/file/d/1O9ALaSa2wdbZaVzdf52ej1mnrLLlUdMr/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 13  | Electrical Engineering  | 39,673  | 39,606  |[Itemlist](https://drive.google.com/file/d/19QanFFHjQ_HnmJIFM2L_3EeZVNex-y8N/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 14  | Genetics          |  17,088 | 16,990  |[Itemlist](https://drive.google.com/file/d/13n_wfPaYM7qaWQHnLAfQe1lUtoJxTUZU/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 15  | Geography         |  47,224 | 46,378  |[Itemlist](https://drive.google.com/file/d/1QCSaHZvR9Ms1KXCQV0JmGIQEJMBuERSU/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 16 | Instrumentation Engineering   | 3,411   | 3,280  |[Itemlist](https://drive.google.com/file/d/1KexK4JcEdZhhZY_72zqlGfgla5GxwLF3/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 17 | Criminal Law  | 35,186  | 32,766 |[Itemlist](https://drive.google.com/file/d/18kHdxB6uYnXsiK9ZwCUTvtQMRM08Zlw7/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 18 | Library Science   | 229,588 | 182,704|[Itemlist](https://drive.google.com/file/d/17PLtEnFvDAE_J45HhHim-z04PXKF61fH/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 19 | Mathematics   | 219,304 | 123,675|[Itemlist](https://drive.google.com/file/d/1CfpRK1V5w3NCLyuyL6cqIx1N1WNw2kG8/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 20 | Mechanical  Engineering     | 37,954  | 36,839 |[Itemlist](https://drive.google.com/file/d/14j9BJy5QTjVqN_2d126Nf1own9tPVa57/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 21 | Medicine      | 227,484 |189,735 |[Itemlist](https://drive.google.com/file/d/1Ei7zDtEPw3T4PLxA3j1zrqXs3ZtNEeNg/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 22 | Meteorology   | 19,373  |18,293  |[Itemlist](https://drive.google.com/file/d/13-Js2DL7F2IoEGBtiGecN-LJm0tNvMTQ/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 23 | NLP           | 3,198   |2,579   |[Itemlist](https://drive.google.com/file/d/1oCEIM67Q1c5ch4l4IRohfzTpwsQkvtev/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 24 | Nuclear Engineering   | 7,364   | 6,799  |[Itemlist](https://drive.google.com/file/d/1kEAqkP4DzDXNiOsp9EbVFOjLUFivJKj9/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 25 | Oceanology    | 66      |  57    |[Itemlist](https://drive.google.com/file/d/1mogqAsINJ79M40XVEPjvRr7w4wipmcOi/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 26 | Physics       | 231,328 | 137,233|[Itemlist](https://drive.google.com/file/d/1eKbKRNu6F3WluHqRkCUC9I6Xi10KbKv4/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 27 | Psychology    | 95,518  | 86,271 |[Itemlist](https://drive.google.com/file/d/1rDg3YMCfY5LIC0h_0aKYCksotopbJBRW/view?usp=sharing) [Corpus]() [Embeddings]()           |
| 28 | Seismology    |  2,244  | 2,060  |[Itemlist]() [Corpus]() [Embeddings]()           |
| 29 | Zoology       | 44,682  | 27,240 |[Itemlist](https://drive.google.com/file/d/1UmuNCFb1g8kQJiNQ7BlUDgcNPYJoB-gA/view?usp=sharing) [Corpus]() [Embeddings]()           |
