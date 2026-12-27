## Yerel dil modelleri

### [LeetCode Qwen Asistan](https://github.com/DogusKrmn/leetcode-qwen-assistant)

LeetCode çözerken editörden ayrılmadan Türkçe ipucu alabilmek için bir Chrome uzantısı geliştirdim. Yan panel, soruyu ve yazdığım kodu okuyup Ollama üzerinden yerel modele iletiyor. Öğretici modunda çözümü adım adım ilerletebiliyor, bir test başarısız olduğunda hata çıktısını kodla birlikte inceleyebiliyorum.

### [RAG ile Token Optimizasyonu](https://github.com/DogusKrmn/rag-token-optimization)

Bir yapay zekâ modelinin doğru ve eksiksiz bir cevap verebilmesi için bir belgenin tamamını okuması gerekiyor mu? Bu sorudan yola çıkarak RAG (Retrieval-Augmented Generation) mimarisinin token tüketimi, yanıt kalitesi ve işlem süresi üzerindeki etkilerini araştırdığım bir proje geliştirdim.

Projede, Ollama üzerinden yerel olarak çalıştırdığım Qwen3-8B dil modelini kullanarak iki farklı yaklaşımı karşılaştırıyorum.

- **Full Context** — Belgenin tamamını modele göndererek cevap üretiyorum.
- **Optimized RAG** — Makine öğrenmesi yöntemleriyle soruyla en alakalı metin parçalarını belirleyip yalnızca bu bölümleri modele gönderiyorum.

Geliştirdiğim arayüz üzerinden her iki yöntemin ürettiği cevapları, tükettiği token miktarını, işlem sürelerini ve modele gönderilen içerikleri yan yana inceleyebiliyorum.

Bu projedeki temel amacım, büyük dil modellerinin sınırlı bağlam pencerelerini daha verimli kullanmak, gereksiz token tüketimini azaltmak ve bunu yaparken cevap kalitesinin ne ölçüde korunabildiğini deneysel olarak araştırmak. Aynı zamanda yerel donanımlarda daha verimli çalışabilecek yapay zekâ sistemleri üzerine deneyim kazanıyorum.

**Kullandığım teknolojiler:** Python · Ollama · Qwen3-8B · RAG · Machine Learning · NLP

## Algoritmalar ve görüntü işleme

- **[Labirent Ajanı](https://github.com/DogusKrmn/Labirent-Ajan-)** · Pygame ile düzenlenebilir bir labirent oluşturdum. Bir duvar ekleyip genişlik öncelikli aramanın (BFS) hangi kareleri ziyaret ettiğini ve en kısa yolun nasıl değiştiğini izleyebilirsiniz.
- **[Kamerayla El Takibi](https://github.com/DogusKrmn/Kamerayla-El-Takibi)** · Python ile kamera görüntüsünde eli algılayan, açık parmakları sayan ve sonucu görüntünün üzerine yazan bir uygulama geliştirdim.
