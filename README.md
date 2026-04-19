<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>青岛电影学院美术馆</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;}

body{
    font-family:-apple-system,BlinkMacSystemFont,"Helvetica Neue","PingFang SC","Microsoft YaHei",sans-serif;
    overflow-x:hidden;
    background:#fff;
    color:#111;
    scroll-behavior:smooth;
}

/* ===== 导航栏 ===== */
header{
    position:fixed;
    width:100%;
    padding:20px 80px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    background:rgba(255,255,255,0.7);
    backdrop-filter:blur(12px);
    z-index:1000;
    transition:0.3s;
}

.logo-text{
    font-weight:600;
    letter-spacing:2px;
}

nav a{
    margin-left:40px;
    text-decoration:none;
    color:#111;
    font-size:14px;
    position:relative;
    transition:0.3s;
}

nav a::after{
    content:"";
    position:absolute;
    bottom:-6px;
    left:0;
    width:0;
    height:2px;
    background:#111;
    transition:0.4s;
}

nav a:hover::after{
    width:100%;
}

nav a.active{
    font-weight:600;
}

/* ===== 首页 ===== */
.hero{
    height:100vh;
    background:url("museum.jpg") center/cover no-repeat;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    color:#fff;
    position:relative;
    filter:brightness(1.1);
}

.hero::after{
    content:"";
    position:absolute;
    inset:0;
    background:linear-gradient(to bottom,rgba(0,0,0,.08),rgba(0,0,0,.25));
}

.hero h1{
    position:relative;
    font-size:60px;
    z-index:2;
}

/* ===== LOGO展示 ===== */
.logo-section{
    height: 100vh
	display:flex
	flex-direction:column
	justify-content:center
	align-items:center
    background:#f5f5f7;
}

.logo-section img{
    width:160px;
    margin-bottom:30px;
}

/* ===== 通用区块 ===== */
.section{
    height:100vh;  
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    padding:0 15%;
    text-align:center;
}
/* ===== 方案1：纯CSS（可直接替换） ===== */
.logo-section {
    position: relative;
    height: 100vh; /* 整屏高度 */
    display: flex;
    justify-content: center;
    align-items: center; /* 文字垂直水平居中 */
    background: url("logo.jpg") center/cover no-repeat; /* 背景图（与 <img> 相同），保持宽高比铺满 */
    overflow: hidden;
}
.logo-section::before {
    content: "";
    position: absolute;
    inset: 0;
    background: inherit;        /* 继承 .logo-section 背景图 */
    filter: blur(4px);          /* 模糊效果 */
    transform: scale(1.05);     /* 微微放大防止边缘露白 */
    z-index: 0;
}
/* 隐藏原 <img> 但保留语义（可让屏幕阅读器读取 alt 文本） */
.logo-section img {
    position: absolute; width: 0; height: 0;
    opacity: 0;
}
.logo-section h2 {
    position: relative;
    z-index: 1;         /* 确保文字在模糊图层之上 */
    color: #fff;        /* 文字颜色：白色，需与背景形成高对比 */
    text-shadow: 0 2px 6px rgba(0,0,0,0.6); /* 可选：文字阴影增强可读性 */
}

.section p{
    max-width:800px;
    margin:30px auto;
    color:#1E1E1E;
    line-height:1.8;
}
#activity {
    position: relative;
    min-height: 100vh;
    background:
        linear-gradient(to bottom, rgba(0,0,0,0.7), rgba(0,0,0,0.8)),
        url("activity.jpg") center/cover no-repeat;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    color: #E9E9E9;
}
/* ===== 横向画廊 ===== */
.gallery-section{
    height:200vh;
    position:relative;
	background:#000;
    color:#fff;
}

.gallery-title{
    text-align:center;
    margin-bottom:60px;
}

.gallery-title h2{
    font-size:48px;
}

.gallery-wrapper{ 
    position:sticky;
    top:0;
    height:100vh;
    display:flex;
    align-items:center;
    overflow:hidden;
}

.gallery-track{
    display:flex;
    gap:80px;
    padding:0 15%;
    transition:transform 0.4s ease;
}

.gallery-item{
    min-width:500px;
    transition:0.4s ease;
    opacity:.4;
    transform:scale(.85);
    position:relative;
}

.gallery-item img{
    width:100%;
    height:650px;
    object-fit:cover;
    border-radius:16px;
}

.gallery-item.active{
    opacity:1;
    transform:scale(1);
}

.caption{
    position:absolute;
    bottom:40px;
    left:40px;
}

/* ===== 页脚 ===== */
footer{
    padding:60px;
    text-align:center;
    background:#111;
    color:#aaa;
}
</style>
</head>

<body>

<header>
    <div class="logo-text">青岛电影学院美术馆</div>
    <nav>
        <a href=" ">首页</a >
        <a href="#about">学校介绍</a >
        <a href="#works">往期作品</a >
        <a href="#activity">展览活动</a >
    </nav>
</header>

<!-- 首页 -->
<section class="hero" id="home">
    <h1></h1>
</section>

<!-- LOGO展示 -->
<section class="logo-section">
    <img src="logo.jpg">
    <h2>视觉符号 · 影像精神</h2>
</section>

<!-- 学校介绍 -->
<section class="section" id="about">
    <h2>学校介绍</h2>
    <p>
        青岛电影学院是一所以电影艺术为特色的高等院校，致力于培养影视创作和技术人才。学院的艺术与技术教育并重，设有电影、电视、戏剧、舞台美术等多个专业方向。学校不仅注重理论知识的传授，更强调实践操作能力的培养，采用项目驱动式教学，通过各类创作实践为学生提供丰富的实战经验。学院内的美术馆作为重要的教学平台，既展示学生们的作品，也为社会公众提供艺术体验的机会。

青岛电影学院在电影创作、影像技术等领域拥有优质的教学资源和师资力量，其独特的校区风貌和浓厚的艺术氛围吸引了来自各地的艺术学子。美术馆定期举办展览和学术活动，促进学生与业内专业人士的互动与交流，推动电影艺术与多媒体创作的融合。通过跨学科的合作，学校力求在传统影像艺术与现代数字媒体技术之间架起桥梁，推动电影及影像文化在国内外的影响力和发展。

青岛电影学院的学科设置及课程体系紧跟行业发展趋势，不断创新，为学生提供一个全方位、多层次的艺术创作与展示平台。通过一系列的艺术展览、影视作品放映及国际学术交流活动，学院为学生们提供了一个展示才华、施展技艺的舞台。
    </p >
</section>

<!-- 横向画廊 -->
<section class="gallery-section" id="works">
    <div class="gallery-title">
        <h2>往期作品</h2>
    </div>

    <div class="gallery-wrapper">
        <div class="gallery-track">

            <div class="gallery-item">                                       
				<img src="work1.jpg">                                       
				<div class="caption">                                           
					<h3>光影构筑</h3>     
				</div>  
	        </div>
            <div class="gallery-item">
				<img src="work2.jpg">
				<div class="caption">
					<h3>城市 · 叙事</h3>
				</div>
			</div>
            <div class="gallery-item">
				<img src="work3.jpg">
				<div class="caption"> 
					<h3>未来片场</h3>
				</div>
			</div>
            <div class="gallery-item">
				<img src="work4.jpg">
				<div class="caption">
					<h3>视觉实验</h3>
				</div>
			</div>
            <div class="gallery-item">
				<img src="work5.jpg">
				<div class="caption">
					<h3>绘画构成</h3>
				</div>
			</div>

        </div>
    </div>
</section>

<!-- 展览活动 -->
<section class="section" id="activity">
    <h2>展览活动：本次展览以光影筑梦，美绘银幕为主题，汇聚经典电影美术设计、场景复原、影像装置与原创影视艺术作品，呈现从镜头美学、服化道细节到数字视效的全维度创作历程。融合互动体验与沉浸式光影空间，串联青岛影视文脉与当代艺术创新，为观众打开电影幕后的美学世界，是影视爱好者与艺术观众不可错过的城市文化盛宴。</h2>
   
</section>

<footer>
© 2026 青岛电影学院美术馆 山东省青岛市黄岛区金沙滩路689号
	   开放时间9:00-17:00
	   鲁公网安备31010402334548号
</footer>

<script>

const track = document.querySelector(".gallery-track");
const items = document.querySelectorAll(".gallery-item");

let current = 0;
let scrollAmount = 0;

function updateActive(){
    items.forEach((item,index)=>{
        item.classList.remove("active");
        if(index === current){
            item.classList.add("active");
        }
    });
}
updateActive();

window.addEventListener("wheel",(e)=>{
    if(document.getElementById("works").getBoundingClientRect().top < window.innerHeight &&
       document.getElementById("works").getBoundingClientRect().bottom > 0){

        scrollAmount += e.deltaY;

        if(scrollAmount > 200 && current < items.length-1){
            current++;
            scrollAmount = 0;
        }

        if(scrollAmount < -200 && current > 0){
            current--;
            scrollAmount = 0;
        }

        track.style.transform = `translateX(-${current * 580}px)`;
        updateActive();
    }
});

/* ===== 导航高亮 ===== */
const sections = document.querySelectorAll("section");
const navLinks = document.querySelectorAll("nav a");

window.addEventListener("scroll",()=>{
    let currentSection = "";

    sections.forEach(section=>{
        const sectionTop = section.offsetTop - 200;
        if(pageYOffset >= sectionTop){
            currentSection = section.getAttribute("id");
        }
    });

    navLinks.forEach(link=>{
        link.classList.remove("active");
        if(link.getAttribute("href") === "#" + currentSection){
            link.classList.add("active");
        }
    });
});

</script>

</body>
</html>
