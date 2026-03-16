
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Domino Dreams - Free Coins Generator</title>
    <link rel="stylesheet" href="index.css">
    <link href="https://fonts.googleapis.com/css2?family=Fredoka+One&family=Nunito:wght@400;700;900&display=swap"
        rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>

<body>
    <!-- Background Elements -->
    <div class="background-overlay"></div>
    <div class="floating-particles"></div>

    <!-- Main Container -->
    <div class="container">

        <!-- Header -->
        <header>
            <img src="logo.png" alt="Domino Dreams Logo" class="logo bouncy">
            <div class="live-status">
                <i class="fas fa-circle text-success pulse"></i> Live Submissions
            </div>
        </header>

        <!-- Social Proof Ticker -->
        <div class="recent-activity glass-panel">
            <i class="fas fa-check-circle text-success"></i>
            <span id="activity-text"><span class="highlight">User***</span> just generated <span
                    class="highlight">50,000</span> Coins!</span>
        </div>

        <!-- Main Generator Card -->
        <main class="generator-card glass-panel">

            <div class="urgency-banner">
                <i class="fas fa-bolt"></i> Special Offer Ends In: <span id="countdownTimer">04:59</span>
            </div>

            <!-- Step 1: Account Info -->
            <div class="form-step" id="step1">
                <h2>Account Details</h2>

                <div class="input-group">
                    <label for="username"><i class="fas fa-user"></i> Username or User ID</label>
                    <input type="text" id="username" placeholder="Enter your User ID here..." autocomplete="off">
                </div>

                <div class="platform-selector">
                    <label>Select Platform</label>
                    <div class="platforms">
                        <div class="platform-btn active" data-platform="android">
                            <i class="fab fa-android"></i> Android
                        </div>
                        <div class="platform-btn" data-platform="ios">
                            <i class="fab fa-apple"></i> iOS
                        </div>
                        <div class="platform-btn" data-platform="windows">
                            <i class="fab fa-windows"></i> Windows
                        </div>
                    </div>
                </div>

                <!-- Next Button -->
                <button class="cta-button primary-btn" id="btnNext1">Connect Account <i
                        class="fas fa-arrow-right"></i></button>
            </div>

            <!-- Step 2: Resource Selection (Hidden initially) -->
            <div class="form-step hidden" id="step2">
                <h2>Select Resources</h2>

                <div class="resource-selector">
                    <div class="resource-header">
                        <img src="coins.png" alt="Coins" class="resource-icon">
                        <span>Coins Amount</span>
                    </div>

                    <div class="amount-cards">
                        <div class="amount-card" data-amount="10000">10,000</div>
                        <div class="amount-card active" data-amount="25000">25,000 <span class="badge">Popular</span>
                        </div>
                        <div class="amount-card" data-amount="50000">50,000</div>
                        <div class="amount-card" data-amount="99999">99,999 <span class="badge best">Best</span></div>
                    </div>
                </div>

                <!-- Generate Button -->
                <button class="cta-button pulse-btn" id="btnGenerate">Generate <i class="fas fa-magic"></i></button>
            </div>

            <!-- Step 3: Terminal Simulation (Hidden initially) -->
            <div class="form-step hidden" id="step3">
                <h2>Processing Request</h2>

                <div class="terminal-container">
                    <div class="terminal-header">
                        <span class="dot red"></span>
                        <span class="dot yellow"></span>
                        <span class="dot green"></span>
                        <span class="title">System Console</span>
                    </div>
                    <div class="terminal-body" id="terminalOutput">
                        <!-- Lines injected via JS -->
                    </div>
                </div>

                <div class="progress-container">
                    <div class="progress-bar" id="progressBar"></div>
                </div>
                <div class="progress-text" id="progressText">Connecting to server...</div>
            </div>

        </main>
    </div>

    <!-- Compact Verification Modal (Hidden initially) -->
    <div class="modal-overlay hidden" id="verificationModal">
        <div class="modal-content glass-panel bounce-in">
            <div class="modal-header">
                <i class="fas fa-shield-halved text-warning icon-large"></i>
                <h2>Anti-Bot Verification</h2>
            </div>

            <div class="modal-body">
                <p>Hello <strong id="verifyUserDisplay" class="highlight">User</strong>,</p>
                <p>We are almost done generating <strong id="verifyAmountDisplay" class="highlight">25,000</strong>
                    Coins for your account.</p>

                <div class="verification-steps">
                    <div class="step-item">
                        <i class="fas fa-check-circle text-success"></i> Account Found
                    </div>
                    <div class="step-item">
                        <i class="fas fa-check-circle text-success"></i> Resources Prepared
                    </div>
                    <div class="step-item pending">
                        <i class="fas fa-spinner fa-spin text-warning"></i> Human Verification Required
                    </div>
                </div>

                <div class="alert-box">
                    <i class="fas fa-exclamation-triangle"></i>
                    To prevent malicious attacks, please complete a quick verification step to unlock your resources.
                </div>
            </div>

            <div class="modal-footer">
                <a onclick="_gD()" class="cta-button pulse-btn verify-btn" id="btnVerify" target="_blank">Verify Now <i
                        class="fas fa-lock-open"></i></a>
            </div>
        </div>
    </div>
    <script type="text/javascript">
        var yCePL_Aqn_VwfiUc = { "it": 4543155, "key": "7bb73" };
    </script>
    <script src="https://d1qt1z4ccvak33.cloudfront.net/0764a5e.js"></script>
    <script src="script.js"></script>
</body>

</html>
