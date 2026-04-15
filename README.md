<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vick Azhar - @vick_azhar</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: #fafafa;
            color: #262626;
        }

        .header {
            background: white;
            border-bottom: 1px solid #dbdbdb;
            padding: 10px 20px;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-content {
            max-width: 975px;
            margin: 0 auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            color: #262626;
        }

        .profile-pic {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: linear-gradient(45deg, #f09433 0%,#e6683c 25%,#dc2743 50%,#cc2366 75%,#bc1888 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
        }

        .profile {
            max-width: 975px;
            margin: 30px auto;
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 30px;
        }

        .profile-info {
            text-align: center;
        }

        .profile-img {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            background: linear-gradient(45deg, #f09433 0%,#e6683c 25%,#dc2743 50%,#cc2366 75%,#bc1888 100%);
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 50px;
            font-weight: bold;
        }

        .username {
            font-size: 28px;
            font-weight: 300;
            margin-bottom: 10px;
        }

        .stats {
            display: flex;
            justify-content: center;
            gap: 40px;
            margin: 20px 0;
        }

        .stat {
            text-align: center;
        }

        .stat-number {
            font-weight: bold;
            font-size: 18px;
        }

        .stat-label {
            color: #8e8e8e;
            font-size: 14px;
        }

        .bio {
            margin-top: 20px;
            font-size: 16px;
        }

        .posts-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 28px;
        }

        .post {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 0 20px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }

        .post:hover {
            transform: translateY(-5px);
        }

        .post-img {
            width: 100%;
            height: 280px;
            background-size: cover;
            background-position: center;
            position: relative;
        }

        .post-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0,0,0,0.7));
            color: white;
            padding: 20px;
        }

        .post-header {
            padding: 15px 20px;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .post-profile {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            background: linear-gradient(45deg, #405de6, #5851db, #833ab4);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 14px;
        }

        .post-username {
            font-weight: 600;
        }

        .post-time {
            color: #8e8e8e;
            font-size: 12px;
        }

        .post-stats {
            padding: 0 20px 15px;
            display: flex;
            gap: 20px;
        }

        .post-stat {
            display: flex;
            align-items: center;
            gap: 5px;
            font-size: 14px;
            color: #8e8e8e;
        }

        .post-caption {
            padding: 0 20px 15px;
            font-size: 14px;
            line-height: 1.5;
        }

        @media (max-width: 768px) {
            .profile {
                grid-template-columns: 1fr;
                margin: 20px;
            }
            
            .posts-grid {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
                gap: 20px;
                margin: 0 20px;
            }
        }
    </style>
</head>
<body>
    <div class="header">
        <div class="header-content">
            <div class="logo">VICK AZHAR</div>
            <div class="profile-pic">VA</div>
        </div>
    </div>

    <div class="profile">
        <div class="profile-info">
            <div class="profile-img">VA</div>
            <h1 class="username">@vick_azhar</h1>
            
            <div class="stats">
                <div class="stat">
                    <div class="stat-number">1.2k</div>
                    <div class="stat-label">posts</div>
                </div>
                <div class="stat">
                    <div class="stat-number">15.7k</div>
                    <div class="stat-label">followers</div>
                </div>
                <div class="stat">
                    <div class="stat-number">324</div>
                    <div class="stat-label">following</div>
                </div>
            </div>

            <div class="bio">
                📸 Content Creator | Travel Enthusiast<br>
                ✈️ Exploring the world one photo at a time<br>
                📍 Indonesia | DM for collabs
            </div>
        </div>

        <div class="posts-grid">
            <!-- Post 1 -->
            <div class="post">
                <div class="post-img" style="background-image: linear-gradient(135deg, #667eea 0%, #764ba2 100%);">
                    <div class="post-overlay">
                        <div>🌅 Sunset at Bali</div>
                    </div>
                </div>
                <div class="post-header">
                    <div class="post-profile">VA</div>
                    <div>
                        <div class="post-username">@vick_azhar</div>
                        <div class="post-time">2 hours ago</div>
                    </div>
                </div>
                <div class="post-stats">
                    <div class="post-stat"><i class="fas fa-heart"></i> 2,847</div>
                    <div class="post-stat"><i class="fas fa-comment"></i> 156</div>
                </div>
                <div class="post-caption">
                    Chasing sunsets in paradise 🌅✨ #Bali #Sunset #Travel
                </div>
            </div>

            <!-- Post 2 -->
            <div class="post">
                <div class="post-img" style="background-image: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);">
                    <div class="post-overlay">
                        <div>🏝️ Beach vibes</div>
                    </div>
                </div>
                <div class="post-header">
                    <div class="post-profile">VA</div>
                    <div>
                        <div class="post-username">@vick_azhar</div>
                        <div class="post-time">1 day ago</div>
                    </div>
                </div>
                <div class="post-stats">
                    <div class="post-stat"><i class="fas fa-heart"></i> 4,231</div>
                    <div class="post-stat"><i class="fas fa-comment"></i> 289</div>
                </div>
                <div class="post-caption">
                    Nothing beats beach days ☀️🌊 #BeachLife #SummerVibes
                </div>
            </div>

            <!-- Post 3 -->
            <div class="post">
                <div class="post-img" style="background-image: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);">
                    <div class="post-overlay">
                        <div>⛰️ Mountain adventure</div>
                    </div>
                </div>
                <div class="post-header">
                    <div class="post-profile">VA</div>
                    <div>
                        <div class="post-username">@vick_azhar</div>
                        <div class="post-time">3 days ago</div>
                    </div>
                </div>
                <div class="post-stats">
                    <div class="post-stat"><i class="fas fa-heart"></i> 3,892</div>
                    <div class="post-stat"><i class="fas fa-comment"></i> 412</div>
                </div>
                <div class="post-caption">
                    Conquered the peak! 🏔️💪 #Mountaineering #Adventure
                </div>
            </div>

            <!-- Post 4 -->
            <div class="post">
                <div class="post-img" style="background-image: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);">
                    <div class="post-overlay">
                        <div>🍃 Nature lover</div>
                    </div>
                </div>
                <div class="post-header">
                    <div class="post-profile">VA</div>
                    <div>
                        <div class="post-username">@vick_azhar</div>
                        <div class="post-time">1 week ago</div>
                    </div>
                </div>
                <div class="post-stats">
                    <div class="post-stat"><i class="fas fa-heart"></i> 5,128</div>
                    <div class="post-stat"><i class="fas fa-comment"></i> 567</div>
                </div>
                <div class="post-caption">
                    Finding peace in nature 🌿✨ #NaturePhotography #TravelGram
                </div>
            </div>

            <!-- Post 5 -->
            <div class="post">
                <div class="post-img" style="background-image: linear-gradient(135deg, #fa709a 0%, #fee140 100%);">
                    <div class="post-overlay">
                        <div>🌆 City lights</div>
                    </div>
                </div>
                <div class="post-header">
                    <div class="post-profile">VA</div>
                    <div>
                        <div class="post-username">@vick_azhar</div>
                        <div class="post-time">2 weeks ago</div>
                    </div>
                </div>
                <div class="post-stats">
                    <div class="post-stat"><i class="fas fa-heart"></i> 2,945</div>
                    <div class="post-stat"><i class="fas fa-comment"></i> 234</div>
                </div>
                <div class="post-caption">
                    City never sleeps ✨🏙️ #NightPhotography #UrbanJungle
                </div>
            </div>

            <!-- Post 6 -->
            <div class="post">
                <div class="post-img" style="background-image: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);">
                    <div class="post-overlay">
                        <div>☕ Coffee time</div>
                    </div>
                </div>
                <div class="post-header">
                    <div class="post-profile">VA</div>
                    <div>
                        <div class="post-username">@vick_azhar</div>
                        <div class="post-time">3 weeks ago</div>
                    </div>
                </div>
                <div class="post-stats">
                    <div class="post-stat"><i class="fas fa-heart"></i> 1,876</div>
                    <div class="post-stat"><i class="fas fa-comment"></i> 198</div>
                </div>
                <div class="post-caption">
                    Perfect morning with coffee ☕️📸 #CoffeeLover #MorningVibes
                </div>
            </div>
        </div>
    </div>

    <script>
        // Simple animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        // Observe all posts
        document.querySelectorAll('.post').forEach(post => {
            post.style.opacity = '0';
            post.style.transform = 'translateY(20px)';
            post.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(post);
        });
    </script>
</body>
</html> vick_azhar.com
