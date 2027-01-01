
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>STORM MTA | Welcome</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #000;
            overflow: hidden;
            font-family: Arial, sans-serif;
        }

        #intro {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            background: #000;
        }

        video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .loading {
            position: absolute;
            bottom: 35px;
            left: 50%;
            transform: translateX(-50%);
            color: #168cff;
            font-size: 14px;
            letter-spacing: 3px;
            text-shadow: 0 0 12px #007bff;
        }
    </style>
</head>

<body>

    <div id="intro">

        <video id="stormVideo"
            autoplay
            muted
            playsinline
            preload="auto">

            <source src="assets/storm-intro.mp4"
                    type="video/mp4">

        </video>

        <div class="loading">
            STORM MTA ROLEPLAY
        </div>

    </div>

    <script>
        const video = document.getElementById("stormVideo");

        // ورود خودکار پس از پایان ویدئو
        video.addEventListener("ended", function() {
            window.location.replace("home.html");
        });

        // تلاش برای پخش خودکار
        video.play().catch(function() {
            console.log("Video playback could not start.");
        });
    </script>

</body>
</html>
