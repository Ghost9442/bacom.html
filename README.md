<script>
let chaos=0;
let metal=0;
let humor=0;
let currentOptions=[];

const story=document.getElementById("story");
const choices=document.getElementById("choices");

function update(text,options){
    story.style.opacity=0;
    setTimeout(()=>{
        story.innerHTML=text;
        story.style.opacity=1;
    },200);

    choices.innerHTML="";
    currentOptions=options;

    options.forEach((opt,index)=>{
        let btn=document.createElement("button");
        btn.innerText=(index+1)+" - "+opt.text;
        btn.onclick=opt.action;
        choices.appendChild(btn);
    });
}

function start(){
    chaos=0; metal=0; humor=0;

    update(
        "Zaman dondu. Elinde taş ekmek var.",
        [
            {text:"Drone'a fırlat",action:()=>{chaos++;next();}},
            {text:"Saat kulesine çık",action:()=>{metal++;next();}},
            {text:"Fırıncıyı uyandır",action:()=>{humor++;next();}}
        ]
    );
}

function next(){
    update(
        "Tofaş Kartal gökyüzünden indi.",
        [
            {text:"Yanla!",action:()=>{metal++;ending();}},
            {text:"Korna çal!",action:()=>{humor++;ending();}},
            {text:"Zenon farları yak!",action:()=>{chaos++;ending();}}
        ]
    );
}

function ending(){

    let score = metal*3 + humor*2 - chaos;
    let number = Math.abs(score) % 45;

    const endings=[
"Metal Tahtın Sahibi Oldun",
"Zaman Sülükleri Kazandı",
"Tofaş Uzay Gemisine Dönüştü",
"Ay Üssü Kahkahayla Çöktü",
"Sessizlik Devi Yok Oldu",
"Evren Hacklendi",
"Kahkaha Enerjisi Patladı",
"Bacom Efsane Oldu",
"Kara Delik Açıldı",
"Yeni Metal Çağ Başladı",
"Direksiyon Sende Kaldı",
"Simülasyon Ortaya Çıktı",
"Kont Kaçtı",
"Dünya Kurtuldu",
"Tofaş Tanrı Moduna Geçti",
"Galaktik BKM Kuruldu",
"Zaman Resetlendi",
"Metal Uyandı",
"Kahkaha Silah Oldu",
"Kaos Tahtı Kuruldu",
"Evren Eğildi",
"Gülme Kupası Parladı",
"Yeni Boyut Açıldı",
"Gerçeklik Çözüldü",
"Bacom Sonsuz Oldu",
"Zaman Seninle Konuştu",
"Metal Rüzgarı Esti",
"Kahkaha Depremi Oldu",
"Uzayda Yanladın",
"Tofaş Warp Yaptı",
"Karanlık Dağıldı",
"Işık Patladı",
"Evren Alkışladı",
"Kont Eridi",
"Drone Ordusu Geldi",
"Metal Fırtına Koptu",
"Zaman Parçalandı",
"Kader Değişti",
"Bacom Kayboldu",
"Yeni Kahraman Doğdu",
"Metal Evren Kuruldu",
"Kahkaha Sonsuzlaştı",
"Zenon Gücü Taştı",
"Direksiyon Kilitlendi",
"Oyun Bitmedi..."
];

    update(
        "<h2>SON #" + number + "</h2><br>"+endings[number]+"<br><br>R tuşuna basarak tekrar oynayabilirsin.",
        []
    );
}

function handleKey(e){
    if(currentOptions.length>0){
        if(e.key==="1" && currentOptions[0]) currentOptions[0].action();
        if(e.key==="2" && currentOptions[1]) currentOptions[1].action();
        if(e.key==="3" && currentOptions[2]) currentOptions[2].action();
    }

    if(e.key==="r" || e.key==="R"){
        start();
    }
}

document.addEventListener("keydown",handleKey);

start();
</script>
