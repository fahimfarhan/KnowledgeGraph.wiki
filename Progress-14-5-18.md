# Current Progress(Summary)
1. Fetch data from twitter and save data in MongoDB (:100: Done)
2. Got stuck with Gate Developer :( , so we were exploring alternatives. Python NLTK seems promising, we have even experimented with some Python NLTK codes. We can sort out nouns and verbs from a given sentence / paragraph. A few minor modifications might be needed in the codes. 
# Future Plans(Summary)
1. Developing an **Algorithm** to identify _Nodes_, _labels_ and _Edges_ from the collected nouns / verbs.
2. Inserting these _Nodes_, _labels_ and _Edges_ inside Neo4j, a graph database, to create our Knowledge Graph

#Details
 আমরা Gate Developer  এর .xml file   এ আটকিয়ে যাই ।  তাই  Python NLTK  দিয়ে কিছু কাজ  করেছি। আমাদের কোড  টুইট থেকে nouns ,verbs  আলাদা করতে পারে।  কিছু  কোড  নিম্নে দেয়া  হলোঃ 

`
def find_nouns_nltk1():
    sentence = "A quick brown fox jumped over the lazy dog and then he eats meat"
    nouns = [token for token, pos in pos_tag(word_tokenize(sentence)) if pos.startswith('N')]
    print(nouns)
    return nouns

`

### output
`
['brown', 'fox', 'dog', 'meat']

`

`
def find_verbs_nltk1():
    sentence = "A quick brown fox jumped over the lazy dog and then he eats meat"
    verbs = [token for token, pos in pos_tag(word_tokenize(sentence)) if pos.startswith('V')]
    print(verbs)
    return verbs
`
### output

`
['jumped', 'eats']
`

 যেহেতু Python  এর কোড-এ variable  এর মদ্ধে nouns ,verbs  আছে, সেহেতু সব কিছু আমাদের  নিয়ন্ত্রনে।  আমরা চাইলে database-এ  ঢুকাতে পারি  ইত্যাদি। 
 
 এখন  আমাদের  কোন **Algorithm**  বানাতে হবে  যাতে _Nodes_, _labels_ , _Edges_   তৈরি করতে পারি।   এর পর  আশা করি Knowledge Graph  তৈরি করতে পারব।  আমাদের মনে হয় এ কাজের জন্য  Neo4j graph database  ব্যবহার  করা যেতে পারে।  (তবে এটা **Algorithm**  বানানর পরের  কাজ) । 
