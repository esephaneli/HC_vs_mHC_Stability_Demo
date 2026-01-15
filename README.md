# HC_vs_mHC_Stability_Demo
DeepSeek mHC

Hyper-Connections (HC) yapısını bir adım öteye taşıyan
DeepSeek-AI’nin yeni mHC makalesini (Manifold-Constrained Hyper-Connections)
kendimce inceleyip yorumlamaya çalıştım.

HC, residual stream’i genişleterek model kapasitesini artırıyor.
Ancak residual mixing matrisi (H_res) kontrolsüz kaldığında,
katmanlar boyunca sinyal ve gradient patlaması gibi
training instability problemleri ortaya çıkabiliyor.

DeepSeek ekibi bu problemi,
H_res matrisini Sinkhorn-Knopp algoritması ile
*doubly stochastic* bir manifold’a projekte ederek ele alıyor.
Böylece residual yol,
identity mapping özelliğini daha iyi koruyor.

Ben de bu fikri daha iyi anlayabilmek için
HC vs mHC farkını gösteren
küçük ve öğretici bir NumPy simülasyonu hazırladım.

📌 Amaç: paper implementasyonu yapmak değil,
makaledeki ana fikri sezgisel olarak görmek ve anlatmak.

Notebook ve kodlar paylaşımda 👇
