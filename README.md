# Taş Kağıt Makas

Kameraya elini göstererek bilgisayara karşı oynadığın taş kağıt makas oyunu.

## Ne yaptım
MediaPipe elimdeki 21 noktayı buluyor. Parmağın ucu bileğe orta eklemden daha uzaksa o parmak açık sayılıyor. Hepsi kapalıysa taş, iki parmak açıksa makas, dört parmak açıksa kağıt. Kazanma ve kaybetme mesajlarını yazdım.

## Ne öğrendim
Görüntü tanıma işlemleri hep zor işlemler gibi geliyordu. Oysa direkt görüntüye gerek yokmuş, nokta koordinatları olarak tutuluyormuş. Tabii sonrasında bizim bu noktaların taş mı, kağıt mı, yoksa kare mi olduğuna karar veren kodları yazmamız lazım.

## Ne düşünüyorum
Taşı ve kağıdı doğru tanıdı. Oyna'ya bastığım anda elim kamerada tam görünmezse "Elini göremedim" diyor. Geri sayım eklense oynaması daha kolay olurdu.

## Kaynak
Fikir için google-ai-edge/mediapipe-samples reposundaki el tanıma örneğinden esinlendim (Apache 2.0). Oradan kod kopyalamadım. Kodu Claude'un yardımıyla VSCode üzerinden yazdım.
