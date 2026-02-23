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

