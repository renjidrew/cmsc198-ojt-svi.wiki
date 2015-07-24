Name searching is very easy if the nature of the data is uniform, complete, and error-free. However, that is hardly the case. Data are prone to spelling mistakes, entries have missing fields, identical records but different persons. And more often than not, there are multiple ways to write a person's name, e.g. John G. Smith is the same as J.G. Smith but if we are to regard them as equals it might introduce false positives as J.G. Smith can also be Jonathan Smith.

That is where record linkage comes in. In record linkage, records are matched to identify if they represent the same entity in one or more databases. Aside from the name, other fields are considered to decrease the percentage of false positives like birth date and mailing address. This process is beneficial in other areas of Natural Language Processing such as data deduplication, entity resolution, and merge-purge (1).

In my practicum, I was tasked to do a Java API for fuzzy name searching. It was specified that it should be language-agnostic and user-adaptive. Language-agnostic in the sense that the algorithm should not be tailored to a particular language and user-adaptive in the sense that it learns from the behavior of the user. The difficult part was that to make the process fast, the data would be hashed using a custom phonetic algorithm. However, this kind of algorithm are heavily dependent on a particular language. For example, Soundex and NYSIIS are designed for searching of English names while Beider Morse Phonetic Matching is tailored for names of Jewish origin (2).

Because some of their clients are government agencies and since there are hardly phonetic algorithms tailored for Asia-Pacific languages, it is perfect for this kind of research. Filipino names and surnames are very varied. There are names of Malayo-Polenesian descent, of Chinese origin, of Hispanic roots, and many others. My stay with the company was short so I proposed to them to make a custom phonetic algorithm among those studied by Peter Christen in his "A Comparison of Personal Name Matching: Techniques and Practical Issues" (3). Also, I have provided an interface for the algorithms so implementations of new phonetic algorithms in the future would be uniform.

I was successful in developing the API and got 96% evaluation. The only problem was that it had difficulties in detecting Chinese names because, generally, Chinese surnames have only one syllable like Yap, Uy, and Ching. Therefore, I recommended that they should consult a linguistic expert in order to address this problem.

**Sources:**

[1] http://cs.anu.edu.au/~Peter.Christen/publications/christen2014anu-data-matching-slides.pdf 

[2] Christen, P. 2012. Data Matching: Concepts and Techniques for Record Linkage, Entity Resolution, and Duplicate Detection. Heidelberg: Springer.

[3] https://cs.anu.edu.au/techreports/2006/TR-CS-06-02.pdf