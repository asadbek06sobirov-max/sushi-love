```
<!doctype html><html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Суши Love, 9 сетов</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
body{margin:0;padding:0 14px 30px;font:16px/1.4 system-ui,sans-serif;background:#f3f7f2;color:#16261a}
h1{color:#2f8f3e}img{width:100%;border-radius:12px}
.c{background:#fff;border-radius:14px;padding:12px;margin-bottom:14px}
button{background:#2f8f3e;color:#fff;border:0;border-radius:10px;padding:10px 18px;font:inherit}
input,select{box-sizing:border-box;width:100%;padding:11px;margin-bottom:8px;font:inherit}
</style></head><body>
<h1>Суши Love: сеты</h1><div id="m"></div>
<h2 id="t"></h2>
<select id="w"><option>Самовывоз</option><option>Доставка</option></select>
<input id="a" placeholder="Адрес (для доставки)">
<input id="p" placeholder="Телефон" type="tel">
<button id="o">Оформить заказ</button><p id="e"></p>
<script>
const S=[
["Илья Муромец","1500 г",3199,"gFPRX6cw/IMG-9203","Крабовый альянс, Крем-рыба, Черная жемчужина гриль, Лазурный, Дар океана гриль, Золотой петушок гриль, Морская искра гриль"],
["Добрыня Никитич","1100 г",2129,"JjqBPHnw/IMG-9205","Крабовый альянс, Филадельфия, Золотой петушок гриль, Розовый бриз гриль, Морская искра гриль"],
["Алёша Попович","720 г",1099,"FqYkspS0/IMG-9206","Лазурный, Дар океана гриль, Золотой петушок гриль"],
["Первое свидание","980 г",2199,"LXSt6B52/IMG-9208","Филадельфия премиум, Креветка грин, Курочка гриль, Сэндвич калифорния"],
["Сет «Фейерверк» + «Новогодний» в подарок","",3299,"RpTrNdgR/IMG-9209","Филадельфия, Крабовый, Коралловый гриль, Дабл гриль, Калифорния гриль, хосомаки с огурцом. Подарок: Сливочная мидия, Чикен лава, хосомаки с кальмаром гриль и с крабом гриль. Декабрь и январь, кроме 31 декабря"],
["Сет «Новогодний»","",1119,"GQwVm944/IMG-9210","Сливочная мидия, Чикен лава, хосомаки с кальмаром гриль и с крабом"],
["Иван да Марья","2100 г",3499,"5h7dbLyh/IMG-9211","Филадельфия, Калифорния гриль, Чикен лава, Коралл, хосомаки лосось гриль, Калифорния смайл гриль, Смак гриль, Филадельфия гриль, Курочка гриль, хосомаки кальмар гриль"],
["Аристократ","1130 г",1649,"S4BjR5sq/IMG-9212","Калифорния смайл гриль, Калифорния в кунжуте, Смак гриль, Безумец гриль, хосомаки с огурцом и с тамаго"],
["Любимка","1200 г",2699,"SwTQz6G8/IMG-9213","Черная жемчужина, Угорь спайси гриль, Филадельфия спайси, Креветка грин, Кальмар унаги гриль"]];
const q=S.map(()=>0),$=i=>document.getElementById(i),T=window.Telegram&&Telegram.WebApp;
if(T){T.ready();T.expand()}
const sum=()=>S.reduce((t,x,i)=>t+x[2]*q[i],0);
const fee=()=>$('w').value=='Доставка'&&sum()&&sum()<1800?99:0;
function total(){$('t').textContent='Итого: '+(sum()+fee())+' ₽'+(fee()?' (доставка 99 ₽)':'')}
S.forEach(([n,g,price,img,d],i)=>{
const c=document.createElement('div');c.className='c';
c.innerHTML=`<img src="https://i.ibb.co/${img}.jpg"><h3>${n}</h3><p>${d}</p><p><b>${price} ₽</b> ${g}</p><button>−</button> <span>0</span> <button>+</button>`;
const b=c.querySelectorAll('button');
const set=k=>{q[i]=Math.max(0,q[i]+k);c.querySelector('span').textContent=q[i];total()};
b[0].onclick=()=>set(-1);b[1].onclick=()=>set(1);$('m').append(c)});
$('w').onchange=total;total();
$('o').onclick=()=>{
const phone=$('p').value.trim(),address=$('a').value.trim(),how=$('w').value;
if(!sum()||!phone||(how=='Доставка'&&!address)){$('e').textContent='Выберите сет и заполните телефон и адрес.';return}
if(!T||T.platform=='unknown'){$('e').textContent='Откройте меню кнопкой в боте.';return}
T.sendData(JSON.stringify({items:S.map((x,i)=>[x[0],q[i],x[2]]).filter(x=>x[1]),delivery:how,fee:fee(),total:sum()+fee(),phone,address}));T.close()};
</script></body></html>

```
