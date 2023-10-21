# Upscaler Rehberi

Bu rehber upscaler modunun patreon versiyonu üzerine yazılmıştır. Nexus sürümü de buna benzer kurulmaktadır ancak patreon sürümü kadar ek ayara ihtiyaç duymamaktadır o yüzden onun için rehbere pek ihtiyaç yoktur.

### Upscaler modunun kurulumu

1. Öncelikle indirdiğiniz rar dosyasını normal bir mod kurarmış gibi kurun.
2. Oyunu tam ekran değil de penceresiz tam ekran modun da çalıştırın. (Nasıl yapıldığını az sonra göstereceğim.)
3. Oyunun ve ENB'nin **DOF (Depth of Field)'unu** kapatın.
4. Yine oyunun ve ENB'nin **TAA** seçeneğininin tikini kaldırın yani kapatın.
4.1. Oyun ekranında bulanıklığa sebep olabileceğini düşündüğünüz ayar veya mod var ise onları da kapatmanızda fayda var.
5. Oyuna giriş yaptığınızda **END** tuşu ile upscaler'ın menüsünü açabilirsiniz. İsterseniz tuşu değiştirebilirisiniz onu da ileri de anlatacağım.

**Ek olarak:** Reshade kullanıyorsanız en az **5.6.0** sürümünü kullandığınıza dikkat edin. Detection Meter kullanıyorsanız da sürümünün en az **v0.17** olmasına dikkat edin.

Oyunu tam ekran değil de penceresiz tam ekran da çalıştırmak için:

SkyrimPrefs.ini'den **bFullScreen= 0** ve **bBorderless= 1** olduğuna dikkat edin.

Eğer SSE Display Tweaks kullanıyorsanız ayarları oradan değiştiriyoruz. Oyunun ini dosyasını ellemenize gerek yok. Bunun için de **''SSE Display Tweaks\SKSE\Plugins''** adresinde bulunan SSEDisplayTweaks.ini dosyasını açın ve ''**Fullscreen= false**'' , ''**Borderless= true**'' , ''**BorderlessUpscale= false**'' değerlerini bu şekilde değiştirin. **(Eğer yanlarında ''#'' işareti varsa kaldırın bu önemli buna dikkat edin aksi takdir de değerler hiç bir anlam ifade etmez.)**

### Upscaler Ayarları

**Şimdi bizi çok ilgilendiren kısma upscaler modunun ayarlarına gelelim:**

**SkyrimUpscalerENBTestBuild\SKSE\Plugins** adresinde bulunan SkyrimUpscaler.ini dosyasını açalım. 

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/a10f9fbd-b107-4871-b65d-e468bd6aee80)

Bu kısımda eğer ekran kartınız **Nvidia ise 0 yani DLSS, AMD ise 1 yani FSR, Intel ise 2 yani XESS** ve son olarak upscaler kullanmak istemiyorsanız ve RTX serisi bir Nvidia ekran kartınız var ise 3'ü seçerek **DLAA** kullanabilirsiniz. (Tam olarak detaylarını bilmiyorum ancak kenar yumuşatma olarak düşünebilirsiniz ve cidden güzel iş çıkartıyor bana göre.)

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/a17afc40-a522-481c-8d53-4c0dce1b09f8)


Gelelim kalite derecemize. Burada en iyi seçeneği seçmek size düşüyor. Tek tek denemeli ve size göre en iyisi hangisiyse onu seçmelisiniz. Zaten bir kere seçtikten sonra bir daha değişmeye gerek duyacağınızı düşünmüyorum. Ancak DLAA kullanacak olanlar kesin olarak 5'i seçmeli eğer seçmezlerse DLAA devre dışı kalacaktır haberiniz olsun. 

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/015f35f6-e637-4af0-a239-52cd82a82f0a)


Ben bu ayarı hiç ellemedim ve ellemenize de pek önermem. İsteyen olursa keyfine göre oynayabilir tabii ki.

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/69d52109-43fe-4a32-9ea2-1cf501adf8f3)

**RTGI ve Comic.fx** gibi Reshade efektleri kullanacaksanız bu ayarı açık yapmalısınız. Ne işe yarıyor derseniz Reshade efektlerini upscale etmeden önce renderlıyor ve upscaler modu ile düzgün çalışmasını sağlıyor. Eğer Reshade üzerinden **DOF** açacaksanız bu ayarı kapatın.

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/cb94fd0a-4654-4292-ac15-74425218c7c1)

Yine size kalmış bir ayar. Ben yine pek oynamadım bu hali ile güzel gözüküyor bana.

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/4558873a-e76e-47a8-b5c6-58bc28ff151a)

Burası biraz önemli. Yine size kalmış bir ayar tabii ki ama ben hangi kalite derecesine hangi ayar öneriliyor onu söyleyeceğim sadece.

0 - Default: Varsayılan ayar olarak geçiyor. Seçtiğiniz kalite derecesinin varsayılan ön ayarını kullanıyor direkt olarak.

1 - Preset A (Perf/Dengeli/Kalite modları için tasarlandı) : Eksik girdileri olan (hareket vektörleri gibi) öğeler için ghostingle mücadele etmeye en uygun eski bir ön ayar. (https://www.technopat.net/2023/05/30/monitorde-ghosting-nedir/)

2 - Preset B: Preset A ile aynı işlevi görüyor ancak Ultra Performans modu için tasarlandı.

3 - Preset C (Perf/Dengeli/Kalite modları için tasarlanmıştır) : Genel olarak mevcut kare bilgilerini tercih eden ön ayar. Genel olarak hızlı oyun içeriği için uygundur.

4 - Preset D Perf/Dengeli/Kalite modları için tasarlanmıştır) : Performans/Dengeli/Kalite modu için varsayılan ön ayardır. Genel olarak görüntü istikrarını destekler. (Ben bu varyantı kullanıyorum.)

5 - Preset E kullanılmıyor :(

6 - Preset F (Ultra Perf/DLAA modları için tasarlanmıştır) : Ultra Performans ve DLAA için varsayılan ön ayardır.

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/21a43d74-0c9e-4814-b0ce-a6f0ecb88e2d)
 
Bu ayar sadece FSR kullananlar için. Oyun FOV'unuz ile aynı olmak zorun da aksi takdir de ghostinge sebep olabilir. (Ghosting hakkında bilgi edinmek isteyenler için: https://www.technopat.net/2023/05/30/monitorde-ghosting-nedir/

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/e75e45fa-4b9d-4d05-9cc9-c00e9f8a4bcf)

SS alırken upscaler menüsünün gizlenmesini sağlar.

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/34ba466d-d46e-4f20-b905-44b415796655)

Bu sekme yine size kalmış. Hangi ayarı hangi tuşa atamak isterseniz. Hangi sayının hangi tuşa denk geldiğini öğrenmek için bu siteye bakabilirsiniz: https://oprypin.github.io/crystal-imgui/ImGui/ImGuiKey.html

───────────────────────────────────────────────────────────────────────────────────────────────────────────

## Notlar ve Patreon versiyonunu nasıl temin edeceğiniz hakkında

**Dip Not: Kalite derecesini değiştirmek için oyunu kapatmalısınız. Diğer seçenekler upscaler modunun menüsünden oyun içindeyken rahatlıkla değiştirilebilir.**

**Dip Not 2: Patreon sürümü normalde paralı ancak isteyen olursa özelden ücretsiz verebilirim. Eğer patreon versiyonunu almak isteyen varsa: https://www.patreon.com/PureDark buradan abone olarak temin edebilirsiniz.**

**Dip Not 3: Alt tarafta bir kaç ayar daha görebiliriniz ancak onlar daha kullanılmıyor. O yüzden onları ellemiyoruz.**

**Dip Not 4: Aramızda 4000 serisi ekran kartı olan varsa onlar için FG (Frame Generation) teknolojisini kullanmakta mümkün ancak bunu kendim de deneyemediğimden anlatamıyorum. Özelden isteyen olursa seve seve yardımcı olurum.**


## EK AYAR

Burası benim gibi 1080p monitöre sahip olan ancak oyunu 2K veya 4K oynamak isteyenler için. (Her oyun için geçerlidir bu arada ancak sadece DSR'e kadar olan yeri uygulasanız yeterli olacaktır diye düşünüyorum. Skyrim biraz daha ayar istiyor)

Öncelikle oyun çözünürlüğümüzü 2K veya 4K için ayarlıyoruz. **2K için 2560x1440, 4K için 3840x2160**. Bunu SkyrimPrefs.ini'den ayarlayabilirsiniz. SSE Display Tweaks kullanıyorsanız onun üzerinden ayarlamanız lazım. Eğer SSE Display Tweaks üzerinden ayarlayacaksanız ayarın yanında ''#'' bu işaret varsa kaldırmayı unutmayın!

Şimdi gelelim ekranımızı 2K veyahut 4K için uyumlu hale getirmeye.

Nvidia Control Panel üzerinden anlatıcam ancak Raden Software ile de benzerdir diye düşünüyorum. Az araştırıp bulabilirsiniz. (Eğer bulamazsanız beraber 
bakarız.)

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/6c0e351c-b2a1-42b6-9344-b104d226474c)

Nvidia Control Panel > Manage 3D Settings > DSR - Factors'e gelip istediğiniz çözünürlüğü aktif edin ve ok'a basıp ardından apply'a basın.

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/966fb2d8-a878-4ea1-aafc-bfcce3abf951)

Ardından Adjust Desktop Size and Positions sekmesine gelin. No scaling seçeneğini seçin ve işaretlediğim kutucukta tik varsa kaldırın. Apply'a basın.

───────────────────────────────────────────────────────────────────────────────────────────────────────────

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/bb3d981c-c82b-484e-99e2-c7d2060b6898)

Son olarak masaüstü çözünürlüğünüzü yeni aktif ettiğiniz çözünürlük olacak şekilde değiştirin. İşlem bu kadar!

───────────────────────────────────────────────────────────────────────────────────────────────────────────

**Dip Not 5: Rehber boyunca bazı kelimeleri veyahut sekme adlarını İngilizce yazdıysam ve anlamanız da sıkıntı çıkardıysa kusura bakmayın. Daha rahat anlamanız için yeteri kadar resim yüklemişimdir umarım.**

**Dip Not 6: Eğer aklınıza kalan bir soru olursa sormaktan çekinmeyin. Aktif olduğum zamanlarda elimden geldiğince cevaplamaya çalışırım.**

![image](https://github.com/AxielT/Upsclaler-Guide/assets/125114641/7356b1bd-0389-41af-9a6b-b0b4b0118e44)









