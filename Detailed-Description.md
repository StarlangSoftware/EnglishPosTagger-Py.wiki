+ [PosTagger](#postagger)

## PosTagger

İngilizce pos tagging için kullanılan PosTagger'ı eğitmek için 

	train(self, corpus: PosTaggedCorpus)
	
eğitilen PosTagger modelini kaydetmek için

	saveModel(self)
	
daha önce eğitilmiş bir PosTagger modelini yüklemek için

	loadModel(self)
	
ve yeni eğitilmiş veya yüklenmiş bir PosTagger modelini kullanarak bir cümleyi taglemek için

	posTag(self, sentence: Sentence) -> Sentence
	
metodu kullanılır.

3 farklı PosTagger modeli desteklenmektedir. Rasgele bir tag ile kelimeleri taglemek için kullanılan

	DummyPosTagger
	
o kelime için en çok kullanılan tag ile kelimeleri tagleyen

	NaivePosTagger
	
ve Hmm tabanlı bir eğitim yapıp buna göre kelimeleri tagleyen

	HmmPosTagger
