<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Beautiful HTML Demo</title>
    <link rel="stylesheet" href="/static/css/style.css">
    <link rel="icon" href="/images/favicon.jpg" type="image/jpeg">
</head>

<body>
    <header>
        <div class="container nav-container">
            <div class="logo">Beautiful HTML Demo</div>
            <nav>
                <a href="index.html">首页</a>
                <a href="#about">关于我们</a>
                <a href="#contact">联系我们</a>
            </nav>
        </div>
    </header>
    <main>
        <section class="hero">
            <h1>欢迎来到 Beautiful HTML Demo</h1>
            <p>简洁 · 大气 · 现代</p>
            <a class="hero-btn" href="#links">了解更多</a>
        </section>
        <section class="links" id="links">
            <h2>精彩示例</h2>
            <div class="gallery-list">
                <div class="gallery-card" data-href="css 实现永动的牛顿钟摆.html">
                    <img src="images/photo_2023-11-04_23-25-20.jpg" alt="牛顿钟摆">
                    <div class="gallery-info">
                        <h3>css 实现永动的牛顿钟摆</h3>
                        <p>纯CSS实现的牛顿摆动画，展现物理动感。</p>
                    </div>
                </div>
                <div class="gallery-card" data-href="三个立体矩形框环绕旋转.html">
                    <img src="images/3d/photo_2023-12-12_00-14-34.jpg" alt="立体矩形环绕">
                    <div class="gallery-info">
                        <h3>三个立体矩形框环绕旋转</h3>
                        <p>3D立体矩形环绕旋转的视觉特效，动感十足。</p>
                    </div>
                </div>
                <div class="gallery-card" data-href="动态增加 select.html">
                    <img src="images/photo_2023-11-21_22-34-27.jpg" alt="动态select">
                    <div class="gallery-info">
                        <h3>动态增加 select</h3>
                        <p>动态添加下拉框选项，交互灵活。</p>
                    </div>
                </div>
                <div class="gallery-card" data-href="拖拽表格.html">
                    <img src="images/photo_2023-12-18_14-05-00.jpg" alt="拖拽表格">
                    <div class="gallery-info">
                        <h3>拖拽表格</h3>
                        <p>支持行拖拽排序的表格，操作直观。</p>
                    </div>
                </div>
                <div class="gallery-card" data-href="3d相册.html">
                    <img src="images/photo_2023-02-12_02-44-21.jpg" alt="3D相册">
                    <div class="gallery-info">
                        <h3>3D炫酷相册</h3>
                        <p>3D环形旋转相册，动感十足，视觉冲击力强。</p>
                    </div>
                </div>
                <div class="gallery-card" data-href="立体相册.html">
                    <img src="images/photo_2023-02-21_00-48-35.jpg" alt="立体相册">
                    <div class="gallery-info">
                        <h3>立体相册</h3>
                        <p>立体环形旋转相册</p>
                    </div>
                </div>
            </div>
        </section>
    </main>
    <footer>
        <div class="container">
            &copy; 2024 Beautiful HTML Demo. 保留所有权利。
        </div>
    </footer>

    <script>
        // gallery-card 整卡可点击跳转
        window.addEventListener('DOMContentLoaded', function () {
            document.querySelectorAll('.gallery-card').forEach(card => {
                card.style.cursor = 'pointer';
                card.addEventListener('click', function () {
                    const href = card.getAttribute('data-href');
                    if (href) window.location.href = href;
                });
            });
        });
    </script>

</body>

</html>
