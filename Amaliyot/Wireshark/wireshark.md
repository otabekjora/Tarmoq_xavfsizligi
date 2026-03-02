# Wireshark dasturi bilan ishalsh.

> Kiberxavfsizlik. Labaratoriya.  
> Bajaruvchi: AX-2301 guruh talabasi `Jo'rayev Otabek`

## Atamalar

1. **Sniffing** - tarmoqdagi trafikni ushalash va kuzatish.  
2. **Packet** - trafik bo'lagi.  
3. **Promiscuous model** - tarmoqdagi barcha packetlarni ko'rish.

## Wireshark dasturi va Npcapni o'rnatish

> Wireshark sniffingni amalga oshirishda ishatiladigan dastur.  
> Npcap tarmoq paketlarini tutib olish uchun xizmat qiladigan drayver.  

Wiresharkni [www.wireshark.org](https://www.wireshark.org/download.html?aktime=1551312054) sayti orqali yuklab olishimiz va o'rnatishimiz mumkin.


### www.wireshark.org saytining ko'rinishi  

![Wairshark saytining ko'rinishi](images/download_wireshark.PNG)

> Kompyuterimiz uchun mos versiyani tanlaymiz va yuklab olamiz.

### Wiresharkni zavod sozlamalari bilan o'rnatish jarayoni.

1. Wiresharkning .EXE faylini admenistrator huquqi bilan ishga tushuramiz.  
![](images/Capture-1.PNG)

2. Litsenziya shartlarini ko'rib chiqamiz, davom etish orqali rozilik bildiramiz.  
![](images/Capture-2.PNG)

3. Pro versiya haqida malumot.  
![](images/Capture-3.PNG)

4. Komponentlarni tanlash. Biz o'rganish maqsadida barcha komponentlarni tanlaymiz.  
![](images/Capture-4.PNG)

5. Wiresharkni tez va oson ishga tushurish uchun _Shortcut_ larni (belgili havola) qayirlarga qo'shishni hamda fayllarni Wareshark orqali ochishni tanlaymiz.  
![](images/Capture-5.PNG)

6. Wiresharkni qayirga o'rnatishni ko'rsatamiz. (Men uni o'zgartirganman)  
![](images/Capture-6.PNG)

7. Npcap  
    > Windowsga __Wireshark__ ni o'rnatish jarayonida __Npcap__ ni o'rnatish avtomatik tavsiya etiladi.  

    ![](images/Capture-7.PNG)

8. USBPcam. Biz hozircha undan foydalanmaymiz.  
![](images/Capture-8.PNG)

9. Wireshark o'rnatilish jarayoning boshlanishi.  
![](images/Capture-9.PNG)

10. Npcap litsenziya shartlarini ko'rib chiqish.  
![](images/Capture-10.PNG)

11. Npcapni sozlash.  
    - Npcap drayveriga kirishga faqat administratorlarga ruxsat berish.  
    - Wi-Fi da foydalanish.
    - Npcap'ni WinPcap APT-ga mos modelda o'rnatish  

    ![](images/Capture-11.PNG)

12. Npcap o'rnatilish jarayoni.  
![](images/Capture-13.PNG)

13. Npcap o'rnatib bo'lingach.  
![](images/Capture-14.PNG)

14. Wireshark o'rnatib bo'lindi.  
![](images/Capture-15.PNG)

15. Dastur bizdan kompyuterni qayta ishga tushirishni so'raydi. (Buni amalga oshirish majburiy emas ammo tavsiya etiladi)  
![](images/Capture-16.PNG)

## Wireshark bilan ishlash  

1. Wireshark dasturini ishga tushuramiz va kuzatmoqchi bo'lgan tarmoq adapterini tanlaymiz. Mening holatimda bu Wi-Fi adapteri.  

    > Biz trafigini ushlayotgan adapter **Interface** diiyiladi.  

    ![](images/Capture-18.PNG)

2. **Capture** tarmoq orqali o‘tayotgan paketlarni tutib olish jarayoni.
![](images/Capture-19.PNG)

3. Wireshark interfeysi asosiy uch qisimdan iborat:
    1. Paketlar ro'yxati. Paketlar haqida umumiy malumot beradi.  
    ![](images/Untitled-1.png)  

    2. Tanlangan paketning ichiki tuzulishi haqida malumot beruvchi qisim.  
    ![](images/Untitled-2.png)  

    3. Tanlangan paketning 16 lik yoki ASCII kodini ko'rsatuvchi qisim.  
    ![](images/Untitled-3.png)  

## Amaliyot  

> Mening kompyuterimda VM o'rnatish uchun resurslar bo'lmaganligi sababli amaliyotni VM da bajara olmayman.

### ICMP protakoli orqali ping yurborish jarayoni.

1. Googlega ping yuborish.  
![](images/Capture-19-1.PNG)  

2. Wireshark filtri orqali ping yuborish va javob olish jarayonini ko'rish.  
    > BU yirda `Echo (ping) request` so'rav, `Echo (ping) reply` javob. Source yuboruvchi, Destination qabul qiluvchi.  

    ![](images/Capture-20.PNG)  

3. Bu yirda paketning haqida malumot olishimiz mumkin.
    - Time to live (TTL) - paketning umri.
    - ICMP - protacol.
    - Source - yuboruvchi ipsi.
    - Destination - qabul qiluvchi ipsi.  

    ![](images/Capture-21.PNG)

### DNS

> DNS - domin nomini ip manziliga o'giruvchi xizmat.

1. Domin nomi orqai ip manzilini olish jarayoni:  
![](images/Capture-22.1.PNG)  

2. Wiresharkda paketlarning uzatilishi.
    - Standard query - dns serverga yuborilgan so'rov.
    - Standard query response - dns server javobi.  

    ![](images/Capture-22.PNG)

3. Localhost yaratib login "admin" va parol "123" kititilgandan kiyingi natija.
![](images/Capture-23.PNG)

4. Http protokolida login va parolning shifrlanmagan holda ketishi.
![](images/Capture-24.PNG)

5. Https da hech narsa chiqmadi. Hech narsani rasmini qo'yishdan mano yo'q.