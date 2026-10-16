HTML

<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ẩm thực Việt Nam - Phở và Bánh mì</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;font-family:Arial,sans-serif;
 background:#fff8ed;color:#493323;
}
.slide{
 display:none;min-height:100vh;padding:35px 8%;
 text-align:center;align-items:center;
 justify-content:center;flex-direction:column;
 animation:fade .5s;
}
.slide.active{display:flex}
h1{color:#b64220;font-size:clamp(30px,5vw,52px)}
h2{color:#b64220;font-size:32px}
p,li{font-size:19px;line-height:1.7}
ul{text-align:left;max-width:750px}
img{
 width:min(90%,650px);height:300px;
 object-fit:cover;border-radius:18px;
 box-shadow:0 5px 18px #0002;
}
.cover{background:linear-gradient(135deg,#fff0d2,#f8c58c)}
button{
 border:0;padding:12px 24px;margin:8px;
 border-radius:25px;background:#b64220;
 color:white;font-size:16px;cursor:pointer;
}
button:hover{background:#762b16}
.controls{
 position:fixed;bottom:12px;left:0;right:0;
 display:flex;justify-content:center;align-items:center;
 background:#fff8eddd;
}
.number{font-weight:bold}
@keyframes fade{
 from{opacity:0;transform:translateY(10px)}
 to{opacity:1;transform:translateY(0)}
}
@media(max-width:600px){
 .slide{padding:25px 6% 80px}
 img{height:220px}
 p,li{font-size:17px}
}
</style>
</head>
<body>

<section class="slide active cover">
 <h1>ẨM THỰC VIỆT NAM</h1>
 <h2>PHỞ VÀ BÁNH MÌ</h2>
 <img src="https://images.unsplash.com/photo-1582878826629-29b7ad1cdc43?auto=format&fit=crop&w=900&q=80"
 alt="Món phở Việt Nam">
 <p>Hai món ăn mang đậm bản sắc dân tộc</p>
 <p><b>Thực hiện:</b> Nhóm ........</p>
</section>

<section class="slide">
 <h2>Slide 2: Giới thiệu chung</h2>
 <p>Việt Nam không chỉ nổi tiếng với cảnh đẹp mà còn được biết đến bởi nền ẩm thực phong phú, đa dạng.</p>
 <p>Trong đó, phở và bánh mì là hai món ăn tiêu biểu, được người Việt yêu thích và được nhiều bạn bè quốc tế biết đến.</p>
 <p>Hai món ăn thể hiện sự khéo léo, sáng tạo và nét đặc trưng trong văn hóa ẩm thực Việt Nam.</p>
</section>

<section class="slide">
 <h2>Slide 3: Phở Việt Nam</h2>
 <img src="https://images.unsplash.com/photo-1582878826629-29b7ad1cdc43?auto=format&fit=crop&w=900&q=80"
 alt="Tô phở nóng">
 <p>Phở là món ăn truyền thống nổi tiếng của Việt Nam, thường được dùng vào bữa sáng nhưng cũng có thể thưởng thức vào bất cứ thời điểm nào trong ngày.</p>
 <p>Phở có nước dùng thơm ngon, bánh phở mềm, thịt bò hoặc thịt gà cùng các loại rau thơm.</p>
</section>

<section class="slide">
 <h2>Slide 4: Nguồn gốc và đặc điểm của phở</h2>
 <ul>
  <li>Phở hình thành ở miền Bắc Việt Nam vào đầu thế kỷ XX.</li><li>Nước dùng được ninh từ xương, kết hợp với các loại gia vị tạo nên hương thơm đặc trưng.</li>
  <li>Hai loại phổ biến là phở bò và phở gà.</li>
  <li>Phở thể hiện sự tinh tế trong cách lựa chọn nguyên liệu và chế biến của người Việt.</li>
 </ul>
</section>

<section class="slide">
 <h2>Slide 5: Bánh mì Việt Nam</h2>
 <img src="https://images.unsplash.com/photo-1600454309261-3dc9b7597637?auto=format&fit=crop&w=900&q=80"
 alt="Bánh mì kẹp">
 <p>Bánh mì Việt Nam là món ăn tiện lợi, nổi bật với lớp vỏ giòn và phần nhân đa dạng.</p>
 <p>Bánh thường có pate, thịt, chả, dưa leo, rau thơm, đồ chua và nước sốt.</p>
 <p>Sự kết hợp hài hòa giữa các nguyên liệu tạo nên hương vị hấp dẫn, khó quên.</p>
</section>

<section class="slide">
 <h2>Slide 6: Đặc điểm của bánh mì</h2>
 <ul>
  <li>Vỏ bánh giòn, ruột bánh mềm.</li>
  <li>Nhân bánh phong phú, phù hợp với nhiều khẩu vị.</li>
  <li>Giá cả tương đối hợp lý, dễ mua và dễ mang theo.</li>
  <li>Bánh mì Việt Nam là sự kết hợp sáng tạo giữa bánh mì du nhập và cách chế biến riêng của người Việt.</li>
 </ul>
</section>

<section class="slide">
 <h2>Slide 7: So sánh phở và bánh mì</h2>
 <p><b>Phở:</b> Món nước nóng, có nước dùng đậm đà, thường được thưởng thức bằng đũa và thìa.</p>
 <p><b>Bánh mì:</b> Món ăn khô, có lớp vỏ giòn, nhân phong phú và rất tiện lợi.</p>
 <p><b>Điểm chung:</b> Cả hai đều phổ biến, dễ tìm thấy ở Việt Nam và góp phần quảng bá văn hóa ẩm thực dân tộc.</p>
</section>

<section class="slide">
 <h2>Slide 8: Giá trị văn hóa</h2>
 <ul>
  <li>Góp phần tạo nên nét đặc trưng của ẩm thực Việt Nam.</li>
  <li>Thể hiện sự sáng tạo và khả năng kết hợp nguyên liệu của người Việt.</li>
  <li>Thu hút khách du lịch trong nước và quốc tế.</li>
  <li>Góp phần quảng bá hình ảnh đất nước, con người Việt Nam đến bạn bè thế giới.</li>
 </ul>
</section>

<section class="slide">
 <h2>Slide 9: Bảo tồn và phát huy</h2>
 <p>Chúng ta cần trân trọng các món ăn truyền thống, giữ gìn hương vị đặc trưng và bảo đảm vệ sinh an toàn thực phẩm.</p>
 <p>Đồng thời, cần giới thiệu phở và bánh mì đến bạn bè quốc tế, góp phần gìn giữ và phát huy giá trị văn hóa ẩm thực Việt Nam.</p>
</section>

<section class="slide cover">
 <h1>KẾT LUẬN</h1>
 <p>Phở và bánh mì không chỉ là những món ăn ngon mà còn là niềm tự hào của người Việt Nam.</p>
 <p>Hãy cùng nhau gìn giữ và lan tỏa nét đẹp ẩm thực Việt Nam!</p><h2> XIN CẢM ƠN THẦY CÔ VÀ CÁC BẠN ĐÃ LẮNG NGHE!</h2>
</section>

<div class="controls">
 <button onclick="change(-1)">❮ Trước</button>
 <span class="number" id="count">1 / 10</span>
 <button onclick="change(1)">Tiếp ❯</button>
 <button onclick="fullScreen()">⛶ Toàn màn hình</button>
</div>

<script>
const slides=document.querySelectorAll('.slide');
let current=0;
function showSlide(){
 slides.forEach((s,i)=>s.classList.toggle('active',i===current));
 document.getElementById('count').textContent=
 (current+1)+' / '+slides.length;
}
function change(step){
 current=(current+step+slides.length)%slides.length;
 showSlide();
}
function fullScreen(){
 if(!document.fullscreenElement){
  document.documentElement.requestFullscreen?.();
 }else{
  document.exitFullscreen?.();
 }
}
document.addEventListener('keydown',e=>{
 if(e.key==='ArrowRight')change(1);
 if(e.key==='ArrowLeft')change(-1);
});
</script>
</body>
</html>