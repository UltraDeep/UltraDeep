
<style>
    body { margin: 0; padding: 28px 16px; background: #f3f6fb; color: #18263b; font-family: system-ui, -apple-system, "Segoe UI", sans-serif; }
    .ultradeep-about { max-width: 980px; margin: auto; padding: clamp(20px, 5vw, 56px); background: white; border: 1px solid #e2e8f0; border-radius: 24px; box-shadow: 0 16px 50px #18355b09; line-height: 1.7; }
    .ultradeep-about h1 { margin: 0 0 16px; font-size: clamp(28px, 5vw, 44px); letter-spacing: -1px; }
    .ultradeep-about h2 { text-align: center; margin: 36px 0 18px; font-size: 24px; letter-spacing: -.5px; }
    .ultradeep-about > p { max-width: 720px; margin: auto; color: #56657a; }
    .ultradeep-about a, .ultradeep-about a:hover { text-decoration: none; }
    .ultradeep-about a:focus-visible { outline: 3px solid #2165d6; outline-offset: 4px; }
    .ultradeep-about img { max-width: 100%; }
    .section-intro { text-align: center; color: #56657a; margin: -10px 0 22px; }
    .site-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 18px; }
    .site-card { display: flex; flex-direction: column; align-items: flex-start; padding: 26px; border-radius: 18px; border: 1px solid #d4e3f6; background: #f1f7ff; color: #173657; transition: transform .18s, box-shadow .18s; }
    .site-card.ultra { background: #eefaf7; border-color: #c9e9e0; color: #124c42; }
    .site-card:hover { transform: translateY(-3px); box-shadow: 0 12px 24px #18355b12; }
    .site-icon { display: grid; place-items: center; width: 48px; height: 48px; border-radius: 12px; background: white; margin-bottom: 18px; }
    .site-icon svg { width: 30px; height: 30px; }
    .site-eyebrow { font-size: 11px; font-weight: 750; letter-spacing: 1.4px; }
    .site-card h3 { font-size: clamp(20px, 3vw, 26px); margin: 6px 0 8px; overflow-wrap: anywhere; }
    .site-card p { font-size: 14px; margin: 0 0 22px; }
    .site-cta { margin-top: auto; font-weight: 700; font-size: 14px; display: flex; gap: 12px; align-items: center; }
    .tech-icons, .social-icons { display: flex; justify-content: center; flex-wrap: wrap; gap: 10px; }
    .tech-icons a { display: flex; align-items: center; gap: 9px; padding: 10px 13px; border: 1px solid #e3e9f1; border-radius: 12px; background: #f9fbfd; color: #34465e; font-size: 12px; font-weight: 600; }
    .tech-icons img { width: 32px; height: 32px; object-fit: contain; }
    .tech-icons a:hover { background: #eef4fd; border-color: #bbd2ee; }
    .social-icons { margin-bottom: 14px; align-items: center; }
    .social-icons a { display: inline-flex; align-items: center; justify-content: center; padding: 6px; border-radius: 10px; }
    .social-icons img { display: block; object-fit: contain; margin: 0 !important; }
    @media (max-width: 600px) { .site-grid { grid-template-columns: 1fr; } .site-card { padding: 22px; } .ultradeep-about h2 { font-size: 21px; } }
    @media (prefers-reduced-motion: reduce) { .site-card { transition: none; } .site-card:hover { transform: none; } }
</style>

<article class="markdown-body entry-content container-lg f5 ultradeep-about" itemprop="text">
<h1 align="center" dir="auto" id="user-content-hey--whats-up">Hello World 👋</h1>
<p align="center" dir="auto">At Ultra-Deep we develop👨‍💻 apps to help people such as educational apps, all of our apps are free, lightweight and can be used offline📶 Our apps are listed in Play Store, App Store(iOS and MacOS), Microsoft App Store and Huawei AppGallery</p>

<section aria-labelledby="our-websites" class="site-section">
<h2 id="our-websites">Explore our websites</h2>
<p class="section-intro">Find your next study resource with Ultra-Deep.</p>
<div class="site-grid">
<a class="site-card tvet" href="https://tvetpapers.co.za/" rel="noopener noreferrer" target="_blank">
<span aria-hidden="true" class="site-icon"><svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.7" viewbox="0 0 24 24"><path d="M3 4h6a4 4 0 0 1 3 1.5A4 4 0 0 1 15 4h6v15h-6a4 4 0 0 0-3 1.5A4 4 0 0 0 9 19H3z"></path><path d="M12 5.5v15M6 8h3M6 12h3M15 8h3M15 12h3"></path></svg></span>
<span class="site-eyebrow">TVET STUDY RESOURCES</span>
<h3>TVETPapers.co.za</h3>
<p>Explore TVET papers and study resources to support your preparation.</p>
<span class="site-cta">Explore TVET Papers <span aria-hidden="true">↗</span></span>
</a>
<a class="site-card ultra" href="https://ultradeep.co.za/" rel="noopener noreferrer" target="_blank">
<span aria-hidden="true" class="site-icon"><svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.7" viewbox="0 0 24 24"><circle cx="12" cy="12" r="9"></circle><path d="M3 12h18M12 3c5 5 5 13 0 18-5-5-5-13 0-18zM5 7h14M5 17h14"></path></svg></span>
<span class="site-eyebrow">EXPLORE ULTRA-DEEP</span>
<h3>UltraDeep.co.za</h3>
<p>Discover educational papers and resources from Ultra-Deep.</p>
<span class="site-cta">Visit Ultra-Deep <span aria-hidden="true">↗</span></span>
</a>
</div>
</section>
<h2 align="center" dir="auto" id="user-content--tech-stack">💻 Tech Stack</h2>
<div align="center" class="tech-icons">
<a href="https://getbootstrap.com/docs/3.4/javascript/" rel="noopener noreferrer" target="_blank" title="Bootstrap">
<img alt="Bootstrap" height="32" src="https://profilinator.rishav.dev/skills-assets/bootstrap-plain.svg"/>
<span>Bootstrap</span></a>
<a href="https://www.w3schools.com/css/" rel="noopener noreferrer" target="_blank" title="CSS3">
<img alt="CSS3" height="32" src="https://profilinator.rishav.dev/skills-assets/css3-original-wordmark.svg"/>
<span>CSS3</span></a>
<a href="https://en.wikipedia.org/wiki/HTML5" rel="noopener noreferrer" target="_blank" title="HTML5">
<img alt="HTML5" height="32" src="https://profilinator.rishav.dev/skills-assets/html5-original-wordmark.svg"/>
<span>HTML5</span></a>
<a href="https://www.javascript.com/" rel="noopener noreferrer" target="_blank" title="JavaScript">
<img alt="JavaScript" height="32" src="https://profilinator.rishav.dev/skills-assets/javascript-original.svg"/>
<span>JavaScript</span></a>
<a href="https://www.cprogramming.com/" rel="noopener noreferrer" target="_blank" title="C">
<img alt="C" height="32" src="https://profilinator.rishav.dev/skills-assets/c-original.svg"/>
<span>C</span></a>
<a href="https://www.php.net/" rel="noopener noreferrer" target="_blank" title="PHP">
<img alt="PHP" height="32" src="https://profilinator.rishav.dev/skills-assets/php-original.svg"/>
<span>PHP</span></a>
<a href="https://www.mysql.com/" rel="noopener noreferrer" target="_blank" title="MySQL">
<img alt="MySQL" height="32" src="https://profilinator.rishav.dev/skills-assets/mysql-original-wordmark.svg"/>
<span>MySQL</span></a>
<a href="https://www.python.org/" rel="noopener noreferrer" target="_blank" title="Python">
<img alt="Python" height="32" src="https://profilinator.rishav.dev/skills-assets/python-original.svg"/>
<span>Python</span></a>
<a href="https://github.com/" rel="noopener noreferrer" target="_blank" title="Git">
<img alt="Git" height="32" src="https://profilinator.rishav.dev/skills-assets/git-scm-icon.svg"/>
<span>Git</span></a>
<a href="https://www.rabbitmq.com/" rel="noopener noreferrer" target="_blank" title="RabbitMQ">
<img alt="RabbitMQ" height="32" src="https://profilinator.rishav.dev/skills-assets/rabbitmq-icon.svg"/>
<span>RabbitMQ</span></a>
<a href="https://wordpress.com/" rel="noopener noreferrer" target="_blank" title="WordPress">
<img alt="WordPress" height="32" src="https://profilinator.rishav.dev/skills-assets/wordpress.png"/>
<span>WordPress</span></a>
<a href="https://dart.dev/" rel="noopener noreferrer" target="_blank" title="Dart">
<img alt="Dart" height="32" src="https://profilinator.rishav.dev/skills-assets/dartlang-icon.svg"/>
<span>Dart</span></a>
<a href="https://mui.com/" rel="noopener noreferrer" target="_blank" title="Material UI">
<img alt="Material UI" height="32" src="https://profilinator.rishav.dev/skills-assets/mui.png"/>
<span>Material UI</span></a>
<a href="https://www.java.com/" rel="noopener noreferrer" target="_blank" title="Java">
<img alt="Java" height="32" src="https://profilinator.rishav.dev/skills-assets/java-original-wordmark.svg"/>
<span>Java</span></a>
<a href="https://kotlinlang.org/" rel="noopener noreferrer" target="_blank" title="Kotlin">
<img alt="Kotlin" height="32" src="https://profilinator.rishav.dev/skills-assets/kotlinlang-icon.svg"/>
<span>Kotlin</span></a>
<a href="https://www.adobe.com/in/products/photoshop.html" rel="noopener noreferrer" target="_blank" title="Photoshop">
<img alt="Photoshop" height="32" src="https://profilinator.rishav.dev/skills-assets/photoshop-plain.svg"/>
<span>Photoshop</span></a>
<a href="https://www.android.com/intl/en_in/" rel="noopener noreferrer" target="_blank" title="Android">
<img alt="Android" height="32" src="https://profilinator.rishav.dev/skills-assets/android-original-wordmark.svg"/>
<span>Android</span></a>
<a href="https://flutter.dev/" rel="noopener noreferrer" target="_blank" title="Flutter">
<img alt="Flutter" height="32" src="https://profilinator.rishav.dev/skills-assets/flutterio-icon.svg"/>
<span>Flutter</span></a>
<a href="https://www.apachefriends.org/" rel="noopener noreferrer" target="_blank" title="XAMPP">
<img alt="XAMPP" height="32" src="https://profilinator.rishav.dev/skills-assets/xampp.png"/>
<span>XAMPP</span></a>
<a href="https://firebase.google.com/" rel="noopener noreferrer" target="_blank" title="Firebase">
<img alt="Firebase" height="32" src="https://profilinator.rishav.dev/skills-assets/firebase.png"/>
<span>Firebase</span></a>
</div>
<h2 align="center" dir="auto" id="user-content--my-socials">🌐 Follow us</h2>
<div align="center" class="social-icons">
<a href="https://www.facebook.com/ultradeepmultimedia/" rel="noopener noreferrer" target="_blank" title="facebook">
<img alt="facebook" src="https://img.shields.io/badge/facebook-%232E87FB.svg?&amp;style=for-the-badge&amp;logo=facebook&amp;logoColor=white" style="margin-bottom: 5px;"/>
</a>
<a href="https://github.com/UltraDeep" rel="noopener noreferrer" target="_blank" title="github">
<img alt="github" src="https://img.shields.io/badge/github-%2324292e.svg?&amp;style=for-the-badge&amp;logo=github&amp;logoColor=white" style="margin-bottom: 5px;"/>
</a>
<a href="https://www.youtube.com/c/UltraDeepMultimedia" rel="noopener noreferrer" target="_blank" title="youtube">
<img alt="youtube" src="https://img.shields.io/badge/youtube-%23EE4831.svg?&amp;style=for-the-badge&amp;logo=youtube&amp;logoColor=white" style="margin-bottom: 5px;"/>
</a>
</div>
<div align="center" class="social-icons" dir="auto">
<a href="https://www.tiktok.com/@ultradeep3" rel="nofollow" title="tiktok logo">
<img alt="tiktok logo" height="40" src="https://tvetpapers.co.za/assets/images/tiktok3.png" style="max-width: 100%;" width="40"/>
</a>
<a href="https://www.youtube.com/c/UltraDeepMultimedia" rel="nofollow" title="youtube logo">
<img alt="youtube logo" height="40" src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/youtube/default.svg" style="max-width: 100%;" width="52"/>
</a>
<a href="https://t.me/+C2VHUG7AnUQzNTE0" rel="nofollow" title="telegram logo">
<img alt="telegram logo" height="40" src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/telegram/default.svg" style="max-width: 100%;" width="52"/>
</a>
<a href="mailto:ultradeepmultimedia@gmail.com" rel="nofollow" title="gmail logo">
<img alt="gmail logo" height="40" src="https://raw.githubusercontent.com/maurodesouza/profile-readme-generator/master/src/assets/icons/social/gmail/default.svg" style="max-width: 100%;" width="52"/>
</a>
</div>
<h2 align="center" dir="auto" id="user-content--github-stats"><img alt="" height="26" src="https://icons.getbootstrap.com/assets/icons/bar-chart-line.svg" style="vertical-align: -3px; margin-right: 8px;" width="26"/>GitHub Stats. Well, sort of 😂</h2>
<div align="center">
<img align="center" alt="UltraDeep GitHub statistics" src="https://github-readme-stats.vercel.app/api?username=UltraDeep&amp;show_icons=true&amp;count_private=true&amp;hide_border=true&amp;theme=highcontrast"/>
</div>
<br/>
<div align="center">
<img align="center" alt="UltraDeep profile views" src="https://komarev.com/ghpvc/?username=UltraDeep&amp;&amp;style=flat-square"/>
</div>
</article>
