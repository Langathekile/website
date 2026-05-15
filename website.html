<?php
// Initialize variables for the calculator
$result = '';
$num1 = '';
$num2 = '';
$operation = 'add';

// Check if the form was submitted
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['calculate'])) {
    // Get and sanitize input values
    $num1 = $_POST['num1'] ?? '';
    $num2 = $_POST['num2'] ?? '';
    $operation = $_POST['operation'] ?? 'add';
    
    // Remove any extra spaces
    $num1 = trim($num1);
    $num2 = trim($num2);
    
    // Validate that both inputs are numeric
    if (is_numeric($num1) && is_numeric($num2)) {
        $num1 = (float)$num1;
        $num2 = (float)$num2;
        
        // Perform the selected operation
        switch ($operation) {
            case 'add':
                $result = $num1 + $num2;
                break;
            case 'subtract':
                $result = $num1 - $num2;
                break;
            case 'multiply':
                $result = $num1 * $num2;
                break;
            case 'divide':
                // Check for division by zero
                if ($num2 == 0) {
                    $result = 'Error: Cannot divide by zero!';
                } else {
                    $result = $num1 / $num2;
                }
                break;
            default:
                $result = 'Invalid operation selected.';
        }
        // Format the result if it's a number
        if (is_numeric($result)) {
            $result = round($result, 4);
        }
    } else {
        $result = 'Please enter valid numbers in both fields.';
    }
}

// Dynamic greeting based on server time
$currentHour = date('H');
if ($currentHour < 12) {
    $greeting = 'Good Morning';
} elseif ($currentHour < 18) {
    $greeting = 'Good Afternoon';
} else {
    $greeting = 'Good Evening';
}
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>PHP Magic Calculator | Simple Dynamic Website</title>
    <style>
        /* ----- CSS STYLES ----- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: system-ui, 'Segoe UI', 'Poppins', 'Inter', sans-serif;
        }

        body {
            background: linear-gradient(145deg, #e0eafc 0%, #cfdef3 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 1.5rem;
        }

        /* Main Card Container */
        .website-card {
            max-width: 650px;
            width: 100%;
            background: rgba(255, 255, 255, 0.97);
            backdrop-filter: blur(2px);
            border-radius: 2.5rem;
            box-shadow: 0 25px 45px -12px rgba(0, 0, 0, 0.35), 0 4px 12px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            transition: transform 0.2s ease;
        }

        .website-card:hover {
            transform: scale(1.01);
        }

        /* Header Section */
        .header {
            background: linear-gradient(135deg, #1a2a6c, #b21f1f, #fdbb4d);
            background-size: 200% 200%;
            padding: 1.8rem 2rem;
            color: white;
            text-align: center;
        }

        .header h1 {
            font-size: 2.2rem;
            font-weight: 700;
            letter-spacing: -0.5px;
            margin-bottom: 0.4rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .greeting-box {
            background: rgba(255,255,255,0.2);
            display: inline-block;
            padding: 0.5rem 1.2rem;
            border-radius: 60px;
            font-size: 1rem;
            font-weight: 500;
            margin-top: 0.5rem;
            backdrop-filter: blur(4px);
        }

        .datetime {
            margin-top: 0.7rem;
            font-size: 0.9rem;
            opacity: 0.9;
            font-weight: 400;
        }

        /* Main content */
        .content {
            padding: 2rem 2rem 2rem 2rem;
        }

        /* Calculator card */
        .calc-container {
            background: #f8faff;
            border-radius: 1.8rem;
            padding: 1.8rem;
            box-shadow: inset 0 1px 3px rgba(0,0,0,0.02), 0 8px 20px rgba(0,0,0,0.05);
            border: 1px solid rgba(255,255,255,0.6);
        }

        .calc-title {
            font-size: 1.5rem;
            font-weight: 600;
            color: #1e2a4a;
            border-left: 5px solid #b21f1f;
            padding-left: 1rem;
            margin-bottom: 1.5rem;
        }

        /* Form elements */
        .input-group {
            margin-bottom: 1.4rem;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 0.8rem;
        }

        .input-group label {
            font-weight: 600;
            color: #1f2b48;
            width: 70px;
            font-size: 1rem;
        }

        .input-group input, .input-group select {
            flex: 1;
            padding: 0.85rem 1rem;
            border: 2px solid #e2e8f0;
            border-radius: 1.2rem;
            font-size: 1rem;
            background: white;
            transition: all 0.2s;
            outline: none;
            color: #0f172a;
        }

        .input-group input:focus, .input-group select:focus {
            border-color: #b21f1f;
            box-shadow: 0 0 0 3px rgba(178,31,31,0.2);
        }

        /* Button row */
        .button-group {
            display: flex;
            justify-content: center;
            margin: 1.5rem 0 1rem;
        }

        .calc-btn {
            background: linear-gradient(95deg, #1a2a6c, #b21f1f);
            border: none;
            padding: 0.9rem 2rem;
            border-radius: 3rem;
            font-weight: bold;
            font-size: 1.1rem;
            color: white;
            cursor: pointer;
            transition: all 0.25s;
            width: 100%;
            max-width: 220px;
            letter-spacing: 0.5px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }

        .calc-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 20px -8px rgba(0,0,0,0.3);
            filter: brightness(1.02);
        }

        .calc-btn:active {
            transform: translateY(1px);
        }

        /* Result Box */
        .result-area {
            margin-top: 1.8rem;
            background: #eef2ff;
            border-radius: 1.5rem;
            padding: 1.2rem;
            text-align: center;
            border-left: 4px solid #fdbb4d;
        }

        .result-label {
            font-weight: 600;
            color: #2d3a5e;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .result-value {
            font-size: 2rem;
            font-weight: 800;
            color: #1a2a6c;
            word-break: break-word;
            margin-top: 0.3rem;
            background: white;
            display: inline-block;
            padding: 0.3rem 1rem;
            border-radius: 60px;
        }

        /* footer / additional PHP info */
        .footer-info {
            margin-top: 2rem;
            text-align: center;
            font-size: 0.8rem;
            color: #4a5568;
            border-top: 1px solid #e2e8f0;
            padding-top: 1.2rem;
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 0.5rem;
        }

        .badge {
            background: #e9ecef;
            padding: 0.2rem 0.7rem;
            border-radius: 30px;
            font-family: monospace;
            font-size: 0.75rem;
        }

        @media (max-width: 550px) {
            .content {
                padding: 1.3rem;
            }
            .input-group {
                flex-direction: column;
                align-items: stretch;
            }
            .input-group label {
                width: auto;
                margin-bottom: 0.2rem;
            }
            .header h1 {
                font-size: 1.7rem;
            }
        }

        .error-style {
            color: #b91c1c;
            background: #ffe3e3;
        }
    </style>
</head>
<body>

<div class="website-card">
    <div class="header">
        <h1>✨ Dynamic WebLab ✨</h1>
        <div class="greeting-box">
            <?php echo $greeting; ?>! 👋
        </div>
        <div class="datetime">
            <?php 
                // Show current date and time with PHP
                date_default_timezone_set('UTC'); // optional, you can change to your timezone
                echo date('l, F j, Y') . ' | ' . date('h:i A');
            ?>
        </div>
    </div>

    <div class="content">
        <!-- PHP-powered Calculator Section -->
        <div class="calc-container">
            <div class="calc-title">🧮 Smart Calculator</div>
            <form method="post" action="<?php echo htmlspecialchars($_SERVER['PHP_SELF']); ?>">
                <div class="input-group">
                    <label>🔢 Number 1</label>
                    <input type="number" step="any" name="num1" value="<?php echo htmlspecialchars($num1); ?>" placeholder="e.g., 42" required>
                </div>
                <div class="input-group">
                    <label>🔢 Number 2</label>
                    <input type="number" step="any" name="num2" value="<?php echo htmlspecialchars($num2); ?>" placeholder="e.g., 7" required>
                </div>
                <div class="input-group">
                    <label>⚙️ Operation</label>
                    <select name="operation">
                        <option value="add" <?php echo ($operation == 'add') ? 'selected' : ''; ?>>➕ Addition (+)</option>
                        <option value="subtract" <?php echo ($operation == 'subtract') ? 'selected' : ''; ?>>➖ Subtraction (-)</option>
                        <option value="multiply" <?php echo ($operation == 'multiply') ? 'selected' : ''; ?>>✖️ Multiplication (×)</option>
                        <option value="divide" <?php echo ($operation == 'divide') ? 'selected' : ''; ?>>➗ Division (÷)</option>
                    </select>
                </div>
                <div class="button-group">
                    <button type="submit" name="calculate" class="calc-btn">Calculate Result ⚡</button>
                </div>
            </form>

            <!-- Result Display (dynamic via PHP) -->
            <div class="result-area">
                <div class="result-label">📐 CALCULATION RESULT</div>
                <div class="result-value <?php echo (strpos($result, 'Error') !== false) ? 'error-style' : ''; ?>">
                    <?php 
                        if ($result !== '') {
                            echo htmlspecialchars($result);
                        } else {
                            echo '— ✨ waiting ✨ —';
                        }
                    ?>
                </div>
            </div>
        </div>

        <!-- Extra PHP features: Server info & small dynamic fact -->
        <div class="footer-info">
            <span>🖥️ PHP Version: <?php echo phpversion(); ?></span>
            <span class="badge">⚡ Server timezone: <?php echo date_default_timezone_get(); ?></span>
            <span>📅 Dynamic greetings + calculator</span>
        </div>
        <div style="text-align: center; margin-top: 12px; font-size: 0.75rem; color: #4b5563;">
            💡 HTML5 + CSS3 + PHP — all in one file. Try any calculation!
        </div>
    </div>
</div>
</body>
</html>