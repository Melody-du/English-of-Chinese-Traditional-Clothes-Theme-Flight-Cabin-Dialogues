[Uploading index.html.html…]()
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>国风华裳 · 客舱对话训练系统</title>
    <style>
        /* ===== 全局 ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: "PingFang SC", "Microsoft YaHei", "Helvetica Neue", sans-serif;
            background: #f2ede7;
            min-height: 100vh;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: flex-start;
        }

        .container {
            max-width: 1100px;
            width: 100%;
            background: #fcf9f5;
            border-radius: 32px;
            padding: 28px 32px 36px;
            box-shadow: 0 16px 60px rgba(120, 80, 50, 0.12);
            border: 1px solid rgba(180, 140, 100, 0.18);
            position: relative;
            overflow: hidden;
        }

        .container::before {
            content: "";
            position: absolute;
            top: -80px;
            right: -80px;
            width: 280px;
            height: 280px;
            background: radial-gradient(circle, rgba(200, 160, 120, 0.08) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 0;
        }
        .container::after {
            content: "";
            position: absolute;
            bottom: -100px;
            left: -100px;
            width: 320px;
            height: 320px;
            background: radial-gradient(circle, rgba(180, 120, 80, 0.06) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 0;
        }

        /* ===== 头部 ===== */
        .header {
            text-align: center;
            padding-bottom: 18px;
            border-bottom: 2px solid #e8ddd0;
            position: relative;
            z-index: 1;
        }

        .header h1 {
            font-size: 28px;
            font-weight: 700;
            color: #4a2a1a;
            letter-spacing: 4px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 14px;
            flex-wrap: wrap;
        }
        .header h1 .icon {
            font-size: 32px;
        }
        .header .sub {
            margin-top: 6px;
            font-size: 14px;
            color: #8a7a6a;
            letter-spacing: 1px;
        }
        .header .sub span {
            background: #e8ddd0;
            padding: 2px 16px;
            border-radius: 20px;
            font-weight: 500;
            color: #4a2a1a;
            margin: 0 4px;
        }

        /* ===== 场景信息 ===== */
        .scene-info {
            margin: 14px 0 18px;
            padding: 12px 20px;
            background: #f5ede4;
            border-radius: 12px;
            border-left: 4px solid #b8863a;
            font-size: 14px;
            color: #5a4a3a;
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
            position: relative;
            z-index: 1;
        }
        .scene-info .icon {
            font-size: 20px;
        }
        .scene-info .badge {
            background: #b8863a;
            color: #fff;
            padding: 2px 14px;
            border-radius: 30px;
            font-size: 12px;
            font-weight: 600;
            margin-left: auto;
        }

        /* ===== 语音状态 ===== */
        .voice-status {
            padding: 8px 16px;
            background: #faf6f0;
            border-radius: 10px;
            font-size: 13px;
            color: #6a5a4a;
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 16px;
            border: 1px solid #e8ddd0;
            flex-wrap: wrap;
            position: relative;
            z-index: 1;
        }
        .voice-status .dot {
            display: inline-block;
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: #28a745;
            transition: 0.3s;
        }
        .voice-status .dot.loading {
            background: #b8863a;
            animation: pulse-dot 1s infinite;
        }
        .voice-status .dot.error {
            background: #dc3545;
        }
        @keyframes pulse-dot {
            0%,
            100% {
                opacity: 1;
                transform: scale(1);
            }
            50% {
                opacity: 0.4;
                transform: scale(0.8);
            }
        }
        .voice-status .status-label {
            font-weight: 500;
        }
        .voice-status .voice-detail {
            font-size: 12px;
            color: #8a7a6a;
            margin-left: auto;
            display: flex;
            gap: 12px;
            align-items: center;
            flex-wrap: wrap;
        }
        .voice-status .voice-detail .voice-tag {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            padding: 2px 10px;
            border-radius: 30px;
            font-weight: 500;
            font-size: 11px;
        }
        .voice-status .voice-detail .voice-tag.female {
            background: #f5ede4;
            color: #8b3a1a;
            border: 1px solid #b8863a;
        }
        .voice-status .voice-detail .voice-tag.male {
            background: #e8f0f5;
            color: #2c5f8a;
            border: 1px solid #2c5f8a;
        }

        /* ===== 环节导航 ===== */
        .section-nav {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 20px;
            padding-bottom: 14px;
            border-bottom: 1px solid #e8ddd0;
            position: relative;
            z-index: 1;
        }
        .sec-btn {
            padding: 8px 18px;
            border-radius: 40px;
            background: #f0e8e0;
            color: #5a4a3a;
            font-size: 13px;
            font-weight: 500;
            cursor: pointer;
            transition: 0.25s ease;
            border: none;
            letter-spacing: 0.3px;
            user-select: none;
            white-space: nowrap;
        }
        .sec-btn:hover {
            background: #e4d8cc;
            transform: translateY(-1px);
        }
        .sec-btn.active {
            background: #5a2d1a;
            color: #fcf9f5;
            box-shadow: 0 4px 16px rgba(90, 45, 26, 0.25);
        }
        .sec-btn .num {
            background: rgba(255, 255, 255, 0.25);
            border-radius: 30px;
            padding: 0 8px;
            font-size: 11px;
            margin-right: 4px;
        }
        .sec-btn.active .num {
            background: rgba(255, 255, 255, 0.2);
        }

        /* ===== 对话容器 ===== */
        .dialogue-section {
            display: none;
            animation: fadeUp 0.4s ease;
            position: relative;
            z-index: 1;
        }
        .dialogue-section.active {
            display: block;
        }

        @keyframes fadeUp {
            0% {
                opacity: 0;
                transform: translateY(16px);
            }
            100% {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .section-title {
            font-size: 18px;
            font-weight: 700;
            color: #5a2d1a;
            margin-bottom: 14px;
            padding: 8px 16px;
            background: #faf6f0;
            border-radius: 12px;
            border-left: 4px solid #b8863a;
            display: flex;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }
        .section-title .icon {
            font-size: 22px;
        }
        .section-title .badge-en {
            font-size: 13px;
            font-weight: 400;
            color: #8a7a6a;
            margin-left: auto;
        }

        /* ===== 对话气泡 ===== */
        .dialogue-item {
            display: flex;
            gap: 14px;
            margin-bottom: 14px;
            align-items: flex-start;
            animation: fadeUp 0.4s ease;
        }
        .dialogue-item .avatar {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 22px;
            flex-shrink: 0;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.06);
            user-select: none;
        }
        .dialogue-item .avatar.crew {
            background: #5a2d1a;
            color: #fcf9f5;
        }
        .dialogue-item .avatar.passenger {
            background: #2c5f8a;
            color: #fcf9f5;
        }
        .dialogue-item .bubble {
            flex: 1;
            padding: 14px 18px;
            border-radius: 16px;
            font-size: 15px;
            line-height: 1.8;
            color: #3d2a1a;
            position: relative;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
            min-width: 0;
        }
        .dialogue-item .bubble.crew-bubble {
            background: #f5ede4;
            border-bottom-left-radius: 4px;
        }
        .dialogue-item .bubble.passenger-bubble {
            background: #e8f0f5;
            border-bottom-right-radius: 4px;
        }
        .dialogue-item .bubble .speaker-label {
            font-size: 12px;
            font-weight: 600;
            color: #8a7a6a;
            margin-bottom: 4px;
            display: flex;
            align-items: center;
            gap: 6px;
            flex-wrap: wrap;
        }
        .dialogue-item .bubble .speaker-label .crew-label {
            color: #5a2d1a;
        }
        .dialogue-item .bubble .speaker-label .passenger-label {
            color: #2c5f8a;
        }
        .dialogue-item .bubble .text {
            font-weight: 500;
            word-break: break-word;
            margin-bottom: 4px;
        }
        .dialogue-item .bubble .text .word {
            display: inline-block;
            cursor: pointer;
            padding: 1px 2px;
            border-radius: 3px;
            transition: background 0.2s;
            position: relative;
            border-bottom: 1px dashed transparent;
        }
        .dialogue-item .bubble .text .word:hover {
            background: #f5ede4;
            border-bottom-color: #b8863a;
        }
        .dialogue-item .bubble .text .word .tooltip {
            display: none;
            position: absolute;
            bottom: 120%;
            left: 50%;
            transform: translateX(-50%);
            background: #5a2d1a;
            color: #fcf9f5;
            padding: 6px 14px;
            border-radius: 8px;
            font-size: 12px;
            font-weight: 400;
            white-space: nowrap;
            z-index: 100;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
            pointer-events: none;
            max-width: 280px;
            white-space: normal;
            word-break: break-word;
            text-align: center;
        }
        .dialogue-item .bubble .text .word .tooltip::after {
            content: "";
            position: absolute;
            top: 100%;
            left: 50%;
            transform: translateX(-50%);
            border: 6px solid transparent;
            border-top-color: #5a2d1a;
        }
        .dialogue-item .bubble .text .word.show-tip .tooltip {
            display: block;
        }
        .dialogue-item .bubble .text .word .pronounce-icon {
            font-size: 10px;
            color: #b8863a;
            margin-left: 2px;
            opacity: 0.6;
        }

        /* 翻译区域 */
        .translation-area {
            margin-top: 6px;
            padding: 8px 12px;
            background: #faf6f0;
            border-radius: 6px;
            border-left: 3px solid #b8863a;
            display: none;
            font-size: 14px;
            color: #4a3a2a;
            line-height: 1.6;
        }
        .translation-area.show {
            display: block;
        }
        .translation-area .label {
            font-weight: 600;
            color: #8a7a6a;
            margin-right: 6px;
        }

        /* 操作按钮行 */
        .action-row {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 8px;
            align-items: center;
        }
        .action-row .btn-sm {
            padding: 4px 16px;
            border-radius: 30px;
            border: none;
            font-size: 12px;
            font-weight: 500;
            cursor: pointer;
            transition: 0.25s ease;
            display: inline-flex;
            align-items: center;
            gap: 4px;
        }
        .action-row .btn-sm.play-audio {
            background: #5a2d1a;
            color: #fcf9f5;
        }
        .action-row .btn-sm.play-audio:hover:not(:disabled) {
            background: #7a3d2a;
        }
        .action-row .btn-sm.play-audio:disabled {
            opacity: 0.4;
            cursor: not-allowed;
        }
        .action-row .btn-sm.play-audio.playing {
            background: #b8863a;
        }
        .action-row .btn-sm.translate-btn {
            background: #e8ddd0;
            color: #4a3a2a;
        }
        .action-row .btn-sm.translate-btn:hover {
            background: #dacfc0;
        }
        .action-row .btn-sm.translate-btn.active {
            background: #b8863a;
            color: #fff;
        }

        .dialogue-item.right {
            flex-direction: row-reverse;
        }
        .dialogue-item.right .bubble {
            border-bottom-right-radius: 16px;
            border-bottom-left-radius: 4px;
        }

        /* ===== 理解问题 ===== */
        .questions-area {
            margin-top: 18px;
            padding: 16px 20px;
            background: #faf6f0;
            border-radius: 14px;
            border: 1px solid #ede5da;
            animation: fadeUp 0.4s ease;
        }
        .questions-area .q-title {
            font-size: 15px;
            font-weight: 700;
            color: #5a2d1a;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .questions-area .q-title .icon {
            font-size: 18px;
        }
        .question-item {
            margin-bottom: 14px;
            padding: 12px 16px;
            background: #fcf9f5;
            border-radius: 10px;
            border: 1px solid #e8ddd0;
        }
        .question-item:last-child {
            margin-bottom: 0;
        }
        .question-item .q-text {
            font-size: 14px;
            font-weight: 600;
            color: #3d2a1a;
            margin-bottom: 8px;
        }
        .question-item .options {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }
        .question-item .options .opt-btn {
            padding: 6px 16px;
            border-radius: 30px;
            border: 2px solid #dacfc0;
            background: #fcf9f5;
            cursor: pointer;
            transition: 0.2s;
            font-size: 13px;
            color: #3d2a1a;
            user-select: none;
        }
        .question-item .options .opt-btn:hover:not(.disabled) {
            border-color: #b8863a;
            background: #f5ede4;
        }
        .question-item .options .opt-btn.correct {
            border-color: #28a745;
            background: #d4edda;
            color: #155724;
        }
        .question-item .options .opt-btn.wrong {
            border-color: #dc3545;
            background: #f8dddd;
            color: #721c24;
        }
        .question-item .options .opt-btn.disabled {
            cursor: default;
            opacity: 0.7;
        }
        .question-item .q-feedback {
            margin-top: 8px;
            padding: 6px 12px;
            border-radius: 6px;
            font-size: 13px;
            display: none;
        }
        .question-item .q-feedback.show {
            display: block;
        }
        .question-item .q-feedback.fb-correct {
            background: #d4edda;
            color: #155724;
            border-left: 3px solid #28a745;
        }
        .question-item .q-feedback.fb-wrong {
            background: #f8dddd;
            color: #721c24;
            border-left: 3px solid #dc3545;
        }

        /* ===== 控制栏 ===== */
        .control-bar {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            align-items: center;
            justify-content: center;
            padding: 14px 20px;
            background: #faf6f0;
            border-radius: 14px;
            border: 1px solid #ede5da;
            position: relative;
            z-index: 1;
            margin-top: 8px;
        }
        .control-bar .btn {
            padding: 10px 28px;
            border: none;
            border-radius: 40px;
            font-size: 15px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.25s ease;
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }
        .control-bar .btn-primary {
            background: #5a2d1a;
            color: #fcf9f5;
            box-shadow: 0 4px 16px rgba(90, 45, 26, 0.18);
        }
        .control-bar .btn-primary:hover:not(:disabled) {
            background: #7a3d2a;
            transform: translateY(-2px);
            box-shadow: 0 6px 24px rgba(90, 45, 26, 0.22);
        }
        .control-bar .btn-primary:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }
        .control-bar .btn-secondary {
            background: #e8ddd0;
            color: #4a3a2a;
        }
        .control-bar .btn-secondary:hover:not(:disabled) {
            background: #dacfc0;
            transform: translateY(-2px);
        }
        .control-bar .btn-secondary:disabled {
            opacity: 0.4;
            cursor: not-allowed;
            transform: none;
        }
        .control-bar .status-text {
            font-size: 14px;
            color: #8a7a6a;
            padding: 4px 16px;
            background: #fcf9f5;
            border-radius: 30px;
            border: 1px solid #e8ddd0;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .control-bar .status-text .dot {
            display: inline-block;
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: #28a745;
            transition: 0.2s;
        }
        .control-bar .status-text .dot.playing {
            background: #dc3545;
            animation: pulse-dot 0.8s infinite;
        }
        .control-bar .progress-info {
            font-size: 13px;
            color: #8a7a6a;
            padding: 4px 12px;
            background: #fcf9f5;
            border-radius: 30px;
            border: 1px solid #e8ddd0;
        }

        /* ===== Toast ===== */
        .toast-container {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 9999;
            max-width: 380px;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .toast {
            padding: 12px 20px;
            border-radius: 12px;
            background: #5a2d1a;
            color: #fcf9f5;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.16);
            font-size: 14px;
            font-weight: 500;
            animation: slideInRight 0.4s ease, fadeOut 0.4s ease 4.5s forwards;
            display: flex;
            align-items: center;
            gap: 10px;
            border-left: 4px solid #b8863a;
        }
        .toast.success {
            background: #1a5a2a;
            border-left-color: #28a745;
        }
        .toast .icon {
            font-size: 18px;
        }
        @keyframes slideInRight {
            0% {
                transform: translateX(120%);
                opacity: 0;
            }
            100% {
                transform: translateX(0);
                opacity: 1;
            }
        }
        @keyframes fadeOut {
            0% {
                opacity: 1;
                transform: translateX(0);
            }
            100% {
                opacity: 0;
                transform: translateX(40px);
            }
        }

        /* ===== 单词弹出 ===== */
        .word-popup {
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            background: #5a2d1a;
            color: #fcf9f5;
            padding: 14px 24px;
            border-radius: 16px;
            font-size: 16px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.25);
            z-index: 999;
            display: none;
            max-width: 90%;
            text-align: center;
            border: 1px solid #b8863a;
            animation: fadeUp 0.3s ease;
        }
        .word-popup .word-en {
            font-size: 20px;
            font-weight: 700;
            color: #fcf9f5;
        }
        .word-popup .word-ipa {
            font-size: 16px;
            color: #f5ede4;
            margin: 2px 0;
        }
        .word-popup .word-zh {
            color: #f5ede4;
            margin-top: 2px;
            font-weight: 400;
        }
        .word-popup .close-popup {
            position: absolute;
            top: -10px;
            right: -10px;
            background: #8b3a1a;
            border: none;
            color: #fff;
            width: 28px;
            height: 28px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 16px;
            line-height: 28px;
            text-align: center;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
        }
        .word-popup .close-popup:hover {
            background: #a04020;
        }

        /* ===== 响应式 ===== */
        @media (max-width: 780px) {
            .container {
                padding: 20px 16px 28px;
            }
            .header h1 {
                font-size: 22px;
                letter-spacing: 2px;
            }
            .sec-btn {
                font-size: 12px;
                padding: 6px 14px;
            }
            .dialogue-item {
                gap: 10px;
            }
            .dialogue-item .avatar {
                width: 36px;
                height: 36px;
                font-size: 18px;
            }
            .dialogue-item .bubble {
                font-size: 14px;
                padding: 12px 14px;
            }
            .control-bar {
                flex-direction: column;
                align-items: stretch;
            }
            .control-bar .btn {
                justify-content: center;
            }
            .control-bar .status-text {
                text-align: center;
                justify-content: center;
            }
            .control-bar .progress-info {
                text-align: center;
            }
            .scene-info {
                font-size: 13px;
                padding: 10px 14px;
                flex-direction: column;
                align-items: flex-start;
            }
            .scene-info .badge {
                margin-left: 0;
            }
            .section-title {
                font-size: 16px;
                flex-wrap: wrap;
            }
            .section-title .badge-en {
                margin-left: 0;
            }
            .question-item .options .opt-btn {
                font-size: 12px;
                padding: 4px 12px;
            }
            .word-popup {
                bottom: 20px;
                padding: 12px 16px;
                font-size: 14px;
                max-width: 95%;
            }
            .word-popup .word-en {
                font-size: 17px;
            }
            .voice-status {
                font-size: 12px;
                padding: 6px 12px;
            }
            .voice-status .voice-detail {
                margin-left: 0;
                width: 100%;
                justify-content: flex-start;
                flex-wrap: wrap;
            }
        }

        @media (max-width: 480px) {
            body {
                padding: 12px;
            }
            .container {
                padding: 14px 10px 20px;
                border-radius: 20px;
            }
            .header h1 {
                font-size: 18px;
                letter-spacing: 1px;
            }
            .header .sub {
                font-size: 12px;
            }
            .sec-btn {
                font-size: 11px;
                padding: 4px 10px;
            }
            .dialogue-item .bubble {
                font-size: 13px;
                padding: 10px 12px;
            }
            .dialogue-item .avatar {
                width: 30px;
                height: 30px;
                font-size: 15px;
            }
            .action-row .btn-sm {
                font-size: 11px;
                padding: 3px 12px;
            }
            .control-bar .btn {
                font-size: 13px;
                padding: 8px 18px;
            }
            .section-title {
                font-size: 14px;
                padding: 6px 12px;
            }
            .questions-area {
                padding: 12px 14px;
            }
            .question-item {
                padding: 10px 12px;
            }
            .question-item .q-text {
                font-size: 13px;
            }
            .question-item .options .opt-btn {
                font-size: 11px;
                padding: 3px 10px;
            }
            .word-popup {
                bottom: 12px;
                padding: 10px 14px;
                font-size: 13px;
            }
            .word-popup .word-en {
                font-size: 15px;
            }
        }

        /* ===== 滚动条 ===== */
        ::-webkit-scrollbar {
            width: 5px;
            height: 5px;
        }
        ::-webkit-scrollbar-track {
            background: #f0e8e0;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb {
            background: #dacfc0;
            border-radius: 10px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #b8863a;
        }
    </style>
</head>
<body>

    <div class="container">

        <!-- ===== 头部 ===== -->
        <div class="header">
            <h1>
                <span class="icon">🎙️</span>
                客舱对话 · 服务场景训练
                <span style="font-size:16px;color:#8a7a6a;font-weight:400;">｜</span>
                <span style="font-size:16px;font-weight:400;color:#8a7a6a;">国风华裳主题航班</span>
            </h1>
            <div class="sub">
                <span>👩 乘务员 · 👨 旅客</span>
                全英文服务 · 六大服务环节 · 单词学习 · 阅读理解
            </div>
        </div>

        <!-- ===== 场景信息 ===== -->
        <div class="scene-info">
            <span class="icon">🛋️</span>
            <span><strong>训练场景：</strong>传统汉服主题航班 · 全英文服务模式 · 涵盖客舱服务六大核心环节</span>
            <span class="badge">🎯 6 环节</span>
        </div>

        <!-- ===== 语音状态 ===== -->
        <div class="voice-status" id="voiceStatus">
            <span class="dot" id="voiceDot"></span>
            <span class="status-label" id="voiceLabel">正在加载语音引擎...</span>
            <span class="voice-detail" id="voiceDetail">
                <span class="voice-tag female" id="femaleTag">👩 乘务员</span>
                <span class="voice-tag male" id="maleTag">👨 旅客</span>
            </span>
        </div>

        <!-- ===== 环节导航 ===== -->
        <div class="section-nav" id="sectionNav">
            <button class="sec-btn active" data-section="0"><span class="num">1</span> 客舱装饰介绍</button>
            <button class="sec-btn" data-section="1"><span class="num">2</span> 汉服文化科普</button>
            <button class="sec-btn" data-section="2"><span class="num">3</span> 服饰图案讲解</button>
            <button class="sec-btn" data-section="3"><span class="num">4</span> 机上互动活动</button>
            <button class="sec-btn" data-section="4"><span class="num">5</span> 汉服文化问答</button>
            <button class="sec-btn" data-section="5"><span class="num">6</span> 文创产品推介</button>
        </div>

        <!-- ===== 对话容器 ===== -->
        <div id="dialogueContainer"></div>

        <!-- ===== 控制栏 ===== -->
        <div class="control-bar">
            <button class="btn btn-primary" id="playAllBtn">▶️ 播放全部对话</button>
            <button class="btn btn-secondary" id="stopBtn" disabled>⏹ 停止播放</button>
            <span class="status-text" id="statusText"><span class="dot" id="statusDot"></span> 就绪</span>
            <span class="progress-info" id="progressInfo">0 / 0</span>
        </div>

        <div style="margin-top:14px;text-align:center;color:#8a7a6a;font-size:13px;position:relative;z-index:1;">
            <span>💡 点击「播放全部对话」可连续朗读当前环节对话。点击任意单词可查看音标与释义。</span>
            <span style="display:block;margin-top:4px;">🔄 左右方向键切换环节 · ESC 停止播放</span>
        </div>

    </div>

    <!-- ===== Toast 容器 ===== -->
    <div class="toast-container" id="toastContainer"></div>

    <!-- ===== 单词弹出 ===== -->
    <div class="word-popup" id="wordPopup">
        <button class="close-popup" id="closePopup">✕</button>
        <div class="word-en" id="popupWordEn"></div>
        <div class="word-ipa" id="popupWordIpa"></div>
        <div class="word-zh" id="popupWordZh"></div>
    </div>

    <!-- ============================================================ -->
    <!-- JavaScript -->
    <!-- ============================================================ -->
    <script>
        (function() {
            'use strict';

            // ============================================================
            //  词汇表 (单词, 音标, 释义)
            // ============================================================
            const VOCAB = {
                'welcome': { ipa: '/ˈwelkəm/', zh: '欢迎' },
                'aboard': { ipa: '/əˈbɔːrd/', zh: '登机；在船上/飞机上' },
                'traditional': { ipa: '/trəˈdɪʃənl/', zh: '传统的' },
                'hanfu': { ipa: '/ˈhɑːnfuː/', zh: '汉服' },
                'themed': { ipa: '/θiːmd/', zh: '主题的' },
                'flight': { ipa: '/flaɪt/', zh: '航班；飞行' },
                'cabin': { ipa: '/ˈkæbɪn/', zh: '客舱；机舱' },
                'decorated': { ipa: '/ˈdekəreɪtɪd/', zh: '装饰的' },
                'elegant': { ipa: '/ˈelɪɡənt/', zh: '优雅的；高雅的' },
                'ornaments': { ipa: '/ˈɔːrnəmənts/', zh: '装饰品；饰物' },
                'immersive': { ipa: '/ɪˈmɜːrsɪv/', zh: '沉浸式的' },
                'atmosphere': { ipa: '/ˈætməsfɪr/', zh: '氛围；气氛' },
                'represent': { ipa: '/ˌreprɪˈzent/', zh: '代表；象征' },
                'aesthetic': { ipa: '/esˈθetɪk/', zh: '美学的；审美的' },
                'values': { ipa: '/ˈvæljuːz/', zh: '价值观；价值' },
                'classical': { ipa: '/ˈklæsɪkl/', zh: '古典的；经典的' },
                'patterns': { ipa: '/ˈpætərnz/', zh: '图案；花纹' },
                'cloud': { ipa: '/klaʊd/', zh: '云；云朵' },
                'peonies': { ipa: '/ˈpiːəniz/', zh: '牡丹花' },
                'geometric': { ipa: '/ˌdʒiːəˈmetrɪk/', zh: '几何的' },
                'designs': { ipa: '/dɪˈzaɪnz/', zh: '设计；图案' },
                'thousands': { ipa: '/ˈθaʊzndz/', zh: '数千' },
                'essence': { ipa: '/ˈesns/', zh: '精髓；本质' },
                'civilization': { ipa: '/ˌsɪvələˈzeɪʃn/', zh: '文明' },
                'curious': { ipa: '/ˈkjʊriəs/', zh: '好奇的' },
                'features': { ipa: '/ˈfiːtʃərz/', zh: '特征；特色' },
                'cross-collars': { ipa: '/krɒs ˈkɒləz/', zh: '交领' },
                'wide': { ipa: '/waɪd/', zh: '宽的；宽阔的' },
                'sleeves': { ipa: '/sliːvz/', zh: '袖子' },
                'cutting': { ipa: '/ˈkʌtɪŋ/', zh: '裁剪；剪裁' },
                'embodies': { ipa: '/ɪmˈbɒdiz/', zh: '体现；表现' },
                'philosophy': { ipa: '/fəˈlɒsəfi/', zh: '哲学' },
                'harmony': { ipa: '/ˈhɑːrməni/', zh: '和谐' },
                'heaven': { ipa: '/ˈhevn/', zh: '天堂；天' },
                'humanity': { ipa: '/hjuːˈmænəti/', zh: '人类；人性' },
                'symbolizes': { ipa: '/ˈsɪmbəlaɪzɪz/', zh: '象征' },
                'peace': { ipa: '/piːs/', zh: '和平' },
                'fortune': { ipa: '/ˈfɔːrtʃən/', zh: '好运；财富' },
                'dragon': { ipa: '/ˈdræɡən/', zh: '龙' },
                'phoenix': { ipa: '/ˈfiːnɪks/', zh: '凤凰' },
                'imperial': { ipa: '/ɪmˈpɪriəl/', zh: '帝王的；皇家的' },
                'dignity': { ipa: '/ˈdɪɡnəti/', zh: '尊严；高贵' },
                'virtue': { ipa: '/ˈvɜːrtʃuː/', zh: '美德；优点' },
                'ceremonial': { ipa: '/ˌserɪˈmoʊniəl/', zh: '仪式的；礼仪的' },
                'participate': { ipa: '/pɑːrˈtɪsɪpeɪt/', zh: '参加；参与' },
                'activities': { ipa: '/ækˈtɪvətiz/', zh: '活动' },
                'guessing': { ipa: '/ˈɡesɪŋ/', zh: '猜谜' },
                'etiquette': { ipa: '/ˈetɪket/', zh: '礼仪' },
                'guide': { ipa: '/ɡaɪd/', zh: '引导；指导' },
                'increasingly': { ipa: '/ɪnˈkriːsɪŋli/', zh: '越来越；日益' },
                'popular': { ipa: '/ˈpɑːpjələr/', zh: '流行的；受欢迎的' },
                'festivals': { ipa: '/ˈfestɪvlz/', zh: '节日' },
                'ceremonies': { ipa: '/ˈserəmoʊniz/', zh: '仪式；典礼' },
                'delighted': { ipa: '/dɪˈlaɪtɪd/', zh: '高兴的；欣喜的' },
                'present': { ipa: '/prɪˈzent/', zh: '呈现；展示' },
                'exclusive': { ipa: '/ɪkˈskluːsɪv/', zh: '独有的；专享的' },
                'miniature': { ipa: '/ˈmɪnətʃər/', zh: '微型的；小型的' },
                'dolls': { ipa: '/dɒlz/', zh: '玩偶；娃娃' },
                'scarves': { ipa: '/skɑːrvz/', zh: '围巾' },
                'exquisite': { ipa: '/ɪkˈskwɪzɪt/', zh: '精美的；精致的' },
                'available': { ipa: '/əˈveɪləbl/', zh: '可获得的；有货的' },
                'purchase': { ipa: '/ˈpɜːrtʃəs/', zh: '购买' },
                'souvenir': { ipa: '/ˌsuːvəˈnɪr/', zh: '纪念品' },
                'carrier': { ipa: '/ˈkæriər/', zh: '载体；承载者' },
                'press': { ipa: '/pres/', zh: '按；压' },
                'call': { ipa: '/kɔːl/', zh: '呼叫；打电话' },
                'button': { ipa: '/ˈbʌtn/', zh: '按钮' },
                'member': { ipa: '/ˈmembər/', zh: '成员' },
                'step': { ipa: '/step/', zh: '步骤' },
                'daily': { ipa: '/ˈdeɪli/', zh: '日常的；每天的' },
                'modern': { ipa: '/ˈmɒdərn/', zh: '现代的' },
                'events': { ipa: '/ɪˈvents/', zh: '活动；事件' },
                'perfect': { ipa: '/ˈpɜːrfɪkt/', zh: '完美的' },
                'cultural': { ipa: '/ˈkʌltʃərəl/', zh: '文化的' },
                'creative': { ipa: '/kriˈeɪtɪv/', zh: '创意的' },
                'products': { ipa: '/ˈprɒdʌkts/', zh: '产品' },
                'including': { ipa: '/ɪnˈkluːdɪŋ/', zh: '包括' },
                'silk': { ipa: '/sɪlk/', zh: '丝绸' },
                'accessory': { ipa: '/əkˈsesəri/', zh: '配饰' },
                'sets': { ipa: '/sets/', zh: '套装；组' },
                'really': { ipa: '/ˈriːəli/', zh: '真正地；确实' },
                'make': { ipa: '/meɪk/', zh: '制作；使得' },
                'fascinating': { ipa: '/ˈfæsɪneɪtɪŋ/', zh: '迷人的；极有趣的' },
                'strong': { ipa: '/strɒŋ/', zh: '强烈的；强壮的' },
                'appreciate': { ipa: '/əˈpriːʃieɪt/', zh: '欣赏；感激' },
                'introduction': { ipa: '/ˌɪntrəˈdʌkʃn/', zh: '介绍；引入' },
                'meaningful': { ipa: '/ˈmiːnɪŋfl/', zh: '有意义的' },
                'definitely': { ipa: '/ˈdefɪnətli/', zh: '肯定；当然' },
                'warm': { ipa: '/wɔːrm/', zh: '温暖的；热情的' },
                'exactly': { ipa: '/ɪɡˈzæktli/', zh: '确切地；正是如此' },
                'embracing': { ipa: '/ɪmˈbreɪsɪŋ/', zh: '拥抱；接受' },
                'recommendation': { ipa: '/ˌrekəmenˈdeɪʃn/', zh: '推荐；建议' },
            };

            // ============================================================
            //  对话数据 (每个环节3-4回合)
            // ============================================================

            const sections = [{
                id: 0,
                title: '客舱装饰介绍',
                icon: '🛋️',
                en: 'Cabin Decoration Introduction',
                dialogues: [{
                    speaker: 'crew',
                    text: 'Welcome aboard our traditional Hanfu themed flight. Our cabin is decorated with elegant Chinese-style ornaments, creating an immersive cultural atmosphere for you.',
                    translation: '欢迎登机，乘坐我们传统的汉服主题航班。我们的客舱装饰有优雅的中国风格饰物，为您营造沉浸式的文化氛围。'
                }, {
                    speaker: 'passenger',
                    text: 'Wow, the decorations are so beautiful. What do these ornaments represent?',
                    translation: '哇，这些装饰太漂亮了。这些饰物代表什么？'
                }, {
                    speaker: 'crew',
                    text: 'They represent traditional Chinese aesthetic values, including classical patterns like clouds, peonies, and geometric designs that have been used for thousands of years.',
                    translation: '它们代表中国传统的审美价值观，包括云纹、牡丹和几何图案等经典纹样，这些图案已经使用了数千年。'
                }, {
                    speaker: 'passenger',
                    text: 'That is really fascinating. I can feel the strong cultural atmosphere here.',
                    translation: '这真的很有趣。我能感受到这里浓厚的文化氛围。'
                }],
                questions: [{
                    question: 'What is the cabin decorated with?',
                    options: [
                        'Modern Western-style ornaments',
                        'Elegant Chinese-style ornaments',
                        'Simple and plain decorations',
                        'No decorations at all'
                    ],
                    correct: 1
                }, {
                    question: 'How long have these classical patterns been used?',
                    options: [
                        'For hundreds of years',
                        'For thousands of years',
                        'For only a few years',
                        'For millions of years'
                    ],
                    correct: 1
                }]
            }, {
                id: 1,
                title: '汉服文化科普',
                icon: '📜',
                en: 'Hanfu Culture Popularization',
                dialogues: [{
                    speaker: 'crew',
                    text: 'Today we would like to share the essence of traditional Chinese Hanfu culture with you. Hanfu is not just clothing, but a carrier of Chinese civilization.',
                    translation: '今天我们想与您分享中国传统汉服文化的精髓。汉服不仅仅是服装，更是中华文明的载体。'
                }, {
                    speaker: 'passenger',
                    text: "I've always been curious about Hanfu. What makes it so special compared to other traditional costumes?",
                    translation: '我一直对汉服很好奇。与其他传统服饰相比，它有什么特别之处？'
                }, {
                    speaker: 'crew',
                    text: 'Hanfu features cross-collars, wide sleeves, and elegant cutting. It embodies the traditional Chinese philosophy of harmony between heaven and humanity.',
                    translation: '汉服以交领、宽袖和优雅的剪裁为特色。它体现了中国传统天人合一的哲学思想。'
                }, {
                    speaker: 'passenger',
                    text: 'I see. It carries so much cultural meaning behind it. I really appreciate this introduction.',
                    translation: '我明白了。它背后承载着如此丰富的文化内涵。我非常感谢这次介绍。'
                }],
                questions: [{
                    question: 'What is Hanfu according to the crew?',
                    options: [
                        'Just a piece of clothing',
                        'A carrier of Chinese civilization',
                        'A modern fashion trend',
                        'Only worn by old people'
                    ],
                    correct: 1
                }, {
                    question: 'What are the features of Hanfu mentioned?',
                    options: [
                        'Tight-fitting and short sleeves',
                        'Cross-collars, wide sleeves and elegant cutting',
                        'Simple and plain design',
                        'Modern and fashionable style'
                    ],
                    correct: 1
                }]
            }, {
                id: 2,
                title: '服饰图案讲解',
                icon: '🏮',
                en: 'Traditional Pattern Explanation',
                dialogues: [{
                    speaker: 'crew',
                    text: 'The patterns on Hanfu are rich in cultural meanings. For example, the cloud pattern symbolizes peace and good fortune.',
                    translation: '汉服上的图案富有文化内涵。例如，云纹象征着和平与好运。'
                }, {
                    speaker: 'passenger',
                    text: "That's fascinating. I also notice there are many dragon and phoenix patterns. What do they represent?",
                    translation: '太有趣了。我还注意到有很多龙凤图案。它们代表什么？'
                }, {
                    speaker: 'crew',
                    text: 'Dragon patterns represent imperial power and dignity, while phoenix patterns symbolize beauty and virtue. They are often used in ceremonial costumes.',
                    translation: '龙纹代表皇权和尊严，而凤纹象征美丽和美德。它们常用于礼服。'
                }, {
                    speaker: 'passenger',
                    text: 'I see. Every pattern has its own story. That makes Hanfu even more meaningful.',
                    translation: '我明白了。每个图案都有自己的故事。这让汉服更加有意义。'
                }],
                questions: [{
                    question: 'What does the cloud pattern symbolize?',
                    options: [
                        'Power and wealth',
                        'Peace and good fortune',
                        'Beauty and virtue',
                        'Love and happiness'
                    ],
                    correct: 1
                }, {
                    question: 'What do dragon patterns represent?',
                    options: [
                        'Beauty and virtue',
                        'Peace and good fortune',
                        'Imperial power and dignity',
                        'Love and romance'
                    ],
                    correct: 2
                }]
            }, {
                id: 3,
                title: '机上互动活动',
                icon: '🎮',
                en: 'In-Flight Interactive Activities',
                dialogues: [{
                    speaker: 'crew',
                    text: 'We have prepared some interesting cultural activities for you today, including a Hanfu pattern guessing game and a traditional etiquette experience.',
                    translation: '今天我们为您准备了一些有趣的文化活动，包括汉服图案猜谜游戏和传统礼仪体验。'
                }, {
                    speaker: 'passenger',
                    text: 'That sounds wonderful! How can I participate in these activities?',
                    translation: '听起来太棒了！我如何参加这些活动？'
                }, {
                    speaker: 'crew',
                    text: 'You can join by pressing the call button. Our crew members will guide you through each activity step by step.',
                    translation: '您可以按下呼叫按钮参加。我们的乘务员会一步步引导您完成每个活动。'
                }, {
                    speaker: 'passenger',
                    text: 'Great! I will definitely join the activities. Thank you for your warm introduction.',
                    translation: '太好了！我一定会参加这些活动。感谢您热情的介绍。'
                }],
                questions: [{
                    question: 'What activities have been prepared for passengers?',
                    options: [
                        'Only a movie show',
                        'A pattern guessing game and etiquette experience',
                        'A dance performance',
                        'A cooking class'
                    ],
                    correct: 1
                }, {
                    question: 'How can passengers join the activities?',
                    options: [
                        'By going to the front of the cabin',
                        'By pressing the call button',
                        'By asking the crew directly',
                        'By filling in a form'
                    ],
                    correct: 1
                }]
            }, {
                id: 4,
                title: '汉服文化问答',
                icon: '💬',
                en: 'Hanfu Cultural Q&A',
                dialogues: [{
                    speaker: 'passenger',
                    text: 'I have a question. Is Hanfu still worn by Chinese people in modern daily life?',
                    translation: '我有一个问题。现代日常生活中，中国人还穿汉服吗？'
                }, {
                    speaker: 'crew',
                    text: "That's a great question. While Hanfu is not worn daily by most people, it has become increasingly popular at traditional festivals, cultural ceremonies, and themed events.",
                    translation: '这个问题问得好。虽然大多数人不日常穿汉服，但它在传统节日、文化仪式和主题活动中越来越受欢迎。'
                }, {
                    speaker: 'passenger',
                    text: 'I see. It seems that Hanfu is more like a cultural symbol now. That is very meaningful.',
                    translation: '我明白了。看来汉服现在更像是一种文化符号。这非常有意义。'
                }, {
                    speaker: 'crew',
                    text: 'Exactly. Hanfu carries the spirit and values of Chinese culture, and it is wonderful to see more people embracing it.',
                    translation: '正是如此。汉服承载着中国文化的精神和价值观，看到越来越多的人接受它，真是太好了。'
                }],
                questions: [{
                    question: 'Do most Chinese people wear Hanfu daily?',
                    options: [
                        'Yes, they wear it every day',
                        'No, it is not worn daily by most people',
                        'Only in winter',
                        'Only in summer'
                    ],
                    correct: 1
                }, {
                    question: 'On what occasions is Hanfu popular now?',
                    options: [
                        'Only on wedding days',
                        'At traditional festivals, cultural ceremonies and themed events',
                        'At business meetings',
                        'At sports events'
                    ],
                    correct: 1
                }]
            }, {
                id: 5,
                title: '文创产品推介',
                icon: '🎁',
                en: 'Cultural Product Promotion',
                dialogues: [{
                    speaker: 'crew',
                    text: 'We are delighted to present our exclusive Hanfu-themed cultural and creative products, including miniature Hanfu dolls, patterned silk scarves, and traditional accessory sets.',
                    translation: '我们很高兴向您展示我们独有的汉服主题文创产品，包括迷你汉服玩偶、印花丝巾和传统配饰套装。'
                }, {
                    speaker: 'passenger',
                    text: 'These products are really exquisite. Are they available for purchase during the flight?',
                    translation: '这些产品真的很精美。它们可以在飞行途中购买吗？'
                }, {
                    speaker: 'crew',
                    text: 'Yes, they are available on board. Each product carries the essence of Chinese traditional culture and makes a perfect souvenir.',
                    translation: '是的，它们可以在机上购买。每件产品都承载着中国传统文化的精髓，是完美的纪念品。'
                }, {
                    speaker: 'passenger',
                    text: 'I will definitely buy some as gifts for my family and friends. Thank you for your recommendation.',
                    translation: '我一定会买一些作为送给家人和朋友的礼物。感谢您的推荐。'
                }],
                questions: [{
                    question: 'What cultural and creative products are introduced?',
                    options: [
                        'Only miniature Hanfu dolls',
                        'Miniature Hanfu dolls, patterned silk scarves, and accessory sets',
                        'Only patterned silk scarves',
                        'Only traditional accessory sets'
                    ],
                    correct: 1
                }, {
                    question: 'Are these products available for purchase?',
                    options: [
                        'No, they are not for sale',
                        'Yes, they are available on board',
                        'Only in the duty-free shop',
                        'Only after landing'
                    ],
                    correct: 1
                }]
            }];

            // ============================================================
            //  状态
            // ============================================================
            let currentSection = 0;
            let isPlayingAll = false;
            let currentUtterance = null;
            let playAllTimeout = null;
            let currentSentenceIndex = 0;
            let totalSentences = 0;
            let voicesLoaded = false;
            let voiceLoading = false;
            let voiceError = false;
            let femaleVoiceObj = null;
            let maleVoiceObj = null;
            let femaleVoiceName = '--';
            let maleVoiceName = '--';

            // DOM 引用
            const container = document.getElementById('dialogueContainer');
            const sectionNav = document.getElementById('sectionNav');
            const playAllBtn = document.getElementById('playAllBtn');
            const stopBtn = document.getElementById('stopBtn');
            const statusText = document.getElementById('statusText');
            const statusDot = document.getElementById('statusDot');
            const progressInfo = document.getElementById('progressInfo');
            const toastContainer = document.getElementById('toastContainer');
            const voiceDot = document.getElementById('voiceDot');
            const voiceLabel = document.getElementById('voiceLabel');
            const femaleTag = document.getElementById('femaleTag');
            const maleTag = document.getElementById('maleTag');

            const wordPopup = document.getElementById('wordPopup');
            const popupWordEn = document.getElementById('popupWordEn');
            const popupWordIpa = document.getElementById('popupWordIpa');
            const popupWordZh = document.getElementById('popupWordZh');
            const closePopupBtn = document.getElementById('closePopup');
            let wordPopupTimeout = null;

            // ============================================================
            //  语音引擎初始化 - 核心优化
            // ============================================================

            // 女声关键词匹配列表 (按优先级排序)
            const FEMALE_KEYWORDS = [
                'samantha', 'victoria', 'zira', 'susan', 'karen',
                'female', 'femenina', 'femme', 'weiblich',
                'google uk english female', 'google us english female',
                'microsoft zira', 'microsoft susan',
                'siri female', 'en-us-female', 'en-gb-female'
            ];

            // 男声关键词匹配列表 (按优先级排序)
            const MALE_KEYWORDS = [
                'daniel', 'alex', 'david', 'mark', 'fred',
                'male', 'masculino', 'homme', 'männlich',
                'google uk english male', 'google us english male',
                'microsoft david', 'microsoft mark',
                'siri male', 'en-us-male', 'en-gb-male'
            ];

            function isFemaleVoice(name) {
                const lower = name.toLowerCase();
                return FEMALE_KEYWORDS.some(keyword => lower.includes(keyword));
            }

            function isMaleVoice(name) {
                const lower = name.toLowerCase();
                return MALE_KEYWORDS.some(keyword => lower.includes(keyword));
            }

            function selectVoices(voices) {
                let bestFemale = null;
                let bestMale = null;

                // 优先选择 Google 语音
                const googleVoices = voices.filter(v => v.name && v.name.toLowerCase().includes('google'));
                const otherVoices = voices.filter(v => v.name && !v.name.toLowerCase().includes('google'));

                // 先检查 Google 语音
                for (const voice of googleVoices) {
                    if (!bestFemale && isFemaleVoice(voice.name)) {
                        bestFemale = voice;
                    }
                    if (!bestMale && isMaleVoice(voice.name)) {
                        bestMale = voice;
                    }
                    if (bestFemale && bestMale) break;
                }

                // 如果还没找到，检查其他语音
                if (!bestFemale || !bestMale) {
                    for (const voice of otherVoices) {
                        if (!bestFemale && isFemaleVoice(voice.name)) {
                            bestFemale = voice;
                        }
                        if (!bestMale && isMaleVoice(voice.name)) {
                            bestMale = voice;
                        }
                        if (bestFemale && bestMale) break;
                    }
                }

                // 如果还没找到女声，使用任何英文语音 + 音调模拟
                if (!bestFemale) {
                    const anyEn = voices.find(v => v.lang && v.lang.startsWith('en'));
                    if (anyEn) bestFemale = anyEn;
                }

                // 如果还没找到男声，使用任何英文语音 + 音调模拟
                if (!bestMale) {
                    const anyEn = voices.find(v => v.lang && v.lang.startsWith('en'));
                    if (anyEn) bestMale = anyEn;
                }

                // 如果男女声都还没找到，使用第一个英文语音
                if (!bestFemale && voices.length > 0) {
                    bestFemale = voices.find(v => v.lang && v.lang.startsWith('en')) || voices[0];
                }
                if (!bestMale && voices.length > 0) {
                    bestMale = voices.find(v => v.lang && v.lang.startsWith('en')) || voices[0];
                }

                return { female: bestFemale, male: bestMale };
            }

            function initVoiceEngine() {
                if (!window.speechSynthesis) {
                    voiceDot.className = 'dot error';
                    voiceLabel.textContent = '❌ 您的浏览器不支持语音合成，请使用 Chrome 或 Edge。';
                    voiceError = true;
                    updateVoiceTags(null, null);
                    return;
                }

                voiceLoading = true;
                voiceDot.className = 'dot loading';
                voiceLabel.textContent = '⏳ 正在加载语音引擎...';

                const tryGetVoices = () => {
                    const voices = window.speechSynthesis.getVoices();
                    if (voices && voices.length > 0) {
                        const result = selectVoices(voices);
                        if (result.female || result.male) {
                            femaleVoiceObj = result.female;
                            maleVoiceObj = result.male;
                            femaleVoiceName = femaleVoiceObj ? femaleVoiceObj.name : '--';
                            maleVoiceName = maleVoiceObj ? maleVoiceObj.name : '--';
                            voicesLoaded = true;
                            voiceLoading = false;
                            voiceDot.className = 'dot';
                            voiceLabel.textContent = '✅ 语音引擎已就绪';
                            updateVoiceTags(femaleVoiceName, maleVoiceName);
                            console.log('🎤 语音引擎已初始化');
                            console.log('👩 乘务员:', femaleVoiceName);
                            console.log('👨 旅客:', maleVoiceName);
                            return true;
                        }
                    }
                    return false;
                };

                // 尝试立即获取
                if (tryGetVoices()) return;

                // 等待语音加载
                window.speechSynthesis.onvoiceschanged = function() {
                    if (tryGetVoices()) {
                        window.speechSynthesis.onvoiceschanged = null;
                    }
                };

                // 超时重试
                let retryCount = 0;
                const maxRetries = 6;
                const retryInterval = setInterval(() => {
                    retryCount++;
                    if (tryGetVoices() || retryCount >= maxRetries) {
                        clearInterval(retryInterval);
                        if (retryCount >= maxRetries && !voicesLoaded) {
                            voiceDot.className = 'dot error';
                            voiceLabel.textContent = '⚠️ 语音加载超时，点击页面任意位置重试。';
                            voiceError = true;
                            voiceLoading = false;
                            updateVoiceTags(null, null);
                            // 点击页面重试
                            document.addEventListener('click', function retryVoice() {
                                if (tryGetVoices()) {
                                    document.removeEventListener('click', retryVoice);
                                    voiceDot.className = 'dot';
                                    voiceLabel.textContent = '✅ 语音引擎已就绪';
                                    voiceError = false;
                                }
                            }, { once: true });
                        }
                    }
                }, 1500);
            }

            function updateVoiceTags(female, male) {
                femaleTag.textContent = '👩 乘务员' + (female ? ': ' + female : ' (未找到)');
                maleTag.textContent = '👨 旅客' + (male ? ': ' + male : ' (未找到)');
                if (!female || !male) {
                    voiceLabel.textContent = '⚠️ 部分语音未找到，将使用音调模拟。';
                    voiceDot.className = 'dot error';
                }
            }

            // ============================================================
            //  Toast
            // ============================================================
            function showToast(message, type) {
                const toast = document.createElement('div');
                toast.className = 'toast' + (type === 'success' ? ' success' : '');
                const icon = type === 'success' ? '✅' : '📢';
                toast.innerHTML = `<span class="icon">${icon}</span> ${message}`;
                toastContainer.appendChild(toast);
                setTimeout(() => {
                    if (toast.parentNode) toast.remove();
                }, 4000);
            }

            // ============================================================
            //  语音合成 - 核心优化 (明确区分男女声)
            // ============================================================
            function speakText(text, voiceGender, callback) {
                if (!window.speechSynthesis) {
                    showToast('⚠️ 您的浏览器不支持语音合成。', '');
                    if (callback) callback();
                    return;
                }

                // 取消之前的语音
                window.speechSynthesis.cancel();

                const utter = new SpeechSynthesisUtterance(text);
                utter.lang = 'en-US';
                utter.volume = 1.0;

                // ===== 核心：根据性别选择语音和音调参数 =====
                if (voiceGender === 'female') {
                    // 女声：优先使用女声语音，否则使用默认语音 + 高音调
                    if (femaleVoiceObj) {
                        utter.voice = femaleVoiceObj;
                        utter.pitch = 1.1;
                    } else {
                        // 使用默认语音，通过音调模拟女声
                        utter.pitch = 1.4;
                        utter.rate = 0.92;
                        // 尝试使用任何英文语音
                        const voices = window.speechSynthesis.getVoices();
                        const enVoice = voices.find(v => v.lang && v.lang.startsWith('en'));
                        if (enVoice) utter.voice = enVoice;
                    }
                } else if (voiceGender === 'male') {
                    // 男声：优先使用男声语音，否则使用默认语音 + 低音调
                    if (maleVoiceObj) {
                        utter.voice = maleVoiceObj;
                        utter.pitch = 0.85;
                    } else {
                        // 使用默认语音，通过音调模拟男声
                        utter.pitch = 0.7;
                        utter.rate = 0.82;
                        const voices = window.speechSynthesis.getVoices();
                        const enVoice = voices.find(v => v.lang && v.lang.startsWith('en'));
                        if (enVoice) utter.voice = enVoice;
                    }
                } else {
                    // 默认：中性
                    utter.pitch = 1.0;
                    utter.rate = 0.85;
                }

                // 如果设置了语音但音调未设置，设置默认音调
                if (utter.pitch === undefined) {
                    if (voiceGender === 'female') utter.pitch = 1.3;
                    else if (voiceGender === 'male') utter.pitch = 0.75;
                    else utter.pitch = 1.0;
                }

                // 语速默认值
                if (utter.rate === undefined) {
                    utter.rate = 0.85;
                }

                if (callback) {
                    utter.onend = callback;
                }
                utter.onerror = function(e) {
                    console.warn('语音合成错误:', e);
                    if (callback) callback();
                };

                currentUtterance = utter;

                try {
                    window.speechSynthesis.speak(utter);
                } catch (e) {
                    console.warn('语音合成异常:', e);
                    if (callback) callback();
                }
            }

            // ============================================================
            //  设置状态
            // ============================================================
            function setStatus(text, isPlaying) {
                statusText.innerHTML = `<span class="dot ${isPlaying ? 'playing' : ''}" id="statusDot"></span> ${text}`;
            }

            function setButtonsEnabled(playing) {
                if (playing) {
                    playAllBtn.disabled = true;
                    stopBtn.disabled = false;
                    document.querySelectorAll('.play-audio').forEach(btn => btn.disabled = true);
                } else {
                    playAllBtn.disabled = false;
                    stopBtn.disabled = true;
                    document.querySelectorAll('.play-audio').forEach(btn => btn.disabled = false);
                    document.querySelectorAll('.play-audio').forEach(btn => {
                        btn.textContent = '🔊 播放';
                        btn.classList.remove('playing');
                    });
                }
            }

            function updateProgress(current, total) {
                progressInfo.textContent = `${current} / ${total}`;
            }

            // ============================================================
            //  渲染对话
            // ============================================================
            function renderSection(sectionId) {
                const section = sections[sectionId];
                if (!section) return;

                totalSentences = section.dialogues.length;

                let html = `
                            <div class="dialogue-section active" id="section-${sectionId}">
                                <div class="section-title">
                                    <span class="icon">${section.icon}</span>
                                    ${section.title}
                                    <span class="badge-en">${section.en}</span>
                                </div>
                        `;

                section.dialogues.forEach((d, idx) => {
                    const isCrew = d.speaker === 'crew';
                    const avatarIcon = isCrew ? '👩' : '👨';
                    const label = isCrew ? '✈️ 乘务员' : '🧳 乘客';
                    const labelClass = isCrew ? 'crew-label' : 'passenger-label';
                    const bubbleClass = isCrew ? 'crew-bubble' : 'passenger-bubble';
                    const alignClass = isCrew ? '' : 'right';
                    const voiceGender = isCrew ? 'female' : 'male';

                    // 将句子拆分为单词
                    const words = d.text.split(/\s+/);
                    const wordSpans = words.map(word => {
                        const clean = word.replace(/[^a-zA-Z']/g, '');
                        if (clean.length === 0) {
                            return `<span class="word">${word}</span>`;
                        }
                        const vocab = VOCAB[clean.toLowerCase()];
                        const hasVocab = !!vocab;
                        return `<span class="word" data-word="${clean}" data-hasvocab="${hasVocab}">${word}</span>`;
                    }).join(' ');

                    const transShow = d._showTrans || false;

                    html += `
                                <div class="dialogue-item ${alignClass}" data-global="${getGlobalIndex(sectionId, idx)}" data-section="${sectionId}" data-dialog="${idx}">
                                    <div class="avatar ${isCrew ? 'crew' : 'passenger'}">${avatarIcon}</div>
                                    <div class="bubble ${bubbleClass}">
                                        <div class="speaker-label">
                                            <span class="${labelClass}">${label}</span>
                                        </div>
                                        <div class="text">${wordSpans}</div>
                                        <div class="translation-area ${transShow ? 'show' : ''}" id="trans-${sectionId}-${idx}">
                                            <span class="label">📖 译文：</span>${d.translation}
                                        </div>
                                        <div class="action-row">
                                            <button class="btn-sm play-audio" data-section="${sectionId}" data-dialog="${idx}" data-voice="${voiceGender}">🔊 播放</button>
                                            <button class="btn-sm translate-btn ${transShow ? 'active' : ''}" data-section="${sectionId}" data-dialog="${idx}">${transShow ? '🙈 隐藏中文' : '🇨🇳 中文'}</button>
                                        </div>
                                    </div>
                                </div>
                            `;
                });

                // 添加理解问题
                if (section.questions && section.questions.length > 0) {
                    html += `<div class="questions-area">`;
                    html += `<div class="q-title"><span class="icon">📝</span> 理解检测</div>`;
                    section.questions.forEach((q, qi) => {
                        const qState = q._answered || false;
                        const qCorrect = q._correct || false;
                        const qSelected = q._selected !== undefined ? q._selected : -1;

                        html += `
                                    <div class="question-item" data-qidx="${qi}">
                                        <div class="q-text">${qi+1}. ${q.question}</div>
                                        <div class="options">
                                    `;
                        q.options.forEach((opt, oi) => {
                            let cls = 'opt-btn';
                            if (qState) {
                                cls += ' disabled';
                                if (oi === q.correct) cls += ' correct';
                                if (oi === qSelected && oi !== q.correct) cls += ' wrong';
                            }
                            html += `<span class="${cls}" data-qidx="${qi}" data-optidx="${oi}">${opt}</span>`;
                        });
                        html += `
                                        </div>
                                        <div class="q-feedback ${qState ? 'show' : ''} ${qState ? (qCorrect ? 'fb-correct' : 'fb-wrong') : ''}" id="qfb-${sectionId}-${qi}">
                                            ${qState ? (qCorrect ? '✅ 回答正确！' : '❌ 回答错误，正确答案是：' + q.options[q.correct]) : ''}
                                        </div>
                                    </div>
                                `;
                    });
                    html += `</div>`;
                }

                html += `</div>`;
                container.innerHTML = html;

                // ---- 绑定事件 ----

                // 播放按钮
                document.querySelectorAll('.play-audio').forEach(btn => {
                    btn.addEventListener('click', function(e) {
                        e.stopPropagation();
                        const sectionId = parseInt(this.dataset.section, 10);
                        const dialogIdx = parseInt(this.dataset.dialog, 10);
                        const voice = this.dataset.voice;
                        playSingleSentence(sectionId, dialogIdx, voice);
                    });
                });

                // 翻译按钮
                document.querySelectorAll('.translate-btn').forEach(btn => {
                    btn.addEventListener('click', function(e) {
                        e.stopPropagation();
                        const sectionId = parseInt(this.dataset.section, 10);
                        const dialogIdx = parseInt(this.dataset.dialog, 10);
                        toggleTranslation(sectionId, dialogIdx);
                    });
                });

                // 单词点击
                document.querySelectorAll('.word').forEach(el => {
                    el.addEventListener('click', function(e) {
                        e.stopPropagation();
                        const word = this.dataset.word;
                        if (word) {
                            handleWordClick(word, e);
                        }
                    });
                });

                // 问题选项点击
                document.querySelectorAll('.question-item .opt-btn:not(.disabled)').forEach(btn => {
                    btn.addEventListener('click', function(e) {
                        e.stopPropagation();
                        const qidx = parseInt(this.dataset.qidx, 10);
                        const optidx = parseInt(this.dataset.optidx, 10);
                        const sectionId = currentSection;
                        handleQuestionAnswer(sectionId, qidx, optidx);
                    });
                });

                // 更新进度
                updateProgress(0, totalSentences);
                updateStatusText();

                if (isPlayingAll) {
                    setButtonsEnabled(true);
                }
            }

            function getGlobalIndex(sectionId, dialogIdx) {
                let count = 0;
                for (let i = 0; i < sectionId; i++) {
                    count += sections[i].dialogues.length;
                }
                return count + dialogIdx;
            }

            function updateStatusText() {
                const section = sections[currentSection];
                if (section) {
                    const total = section.dialogues.length;
                    const done = countAnswered(section);
                    if (done === total && total > 0) {
                        setStatus('✅ 已完成所有对话学习', false);
                    } else {
                        setStatus('就绪', false);
                    }
                    updateProgress(done, total);
                }
            }

            function countAnswered(section) {
                let count = 0;
                section.dialogues.forEach(d => {
                    if (d._played) count++;
                });
                return count;
            }

            // ============================================================
            //  翻译切换
            // ============================================================
            function toggleTranslation(sectionId, dialogIdx) {
                const section = sections[sectionId];
                if (!section) return;
                const dialog = section.dialogues[dialogIdx];
                if (!dialog) return;

                dialog._showTrans = !dialog._showTrans;
                const area = document.getElementById(`trans-${sectionId}-${dialogIdx}`);
                const btn = document.querySelector(
                    `.translate-btn[data-section="${sectionId}"][data-dialog="${dialogIdx}"]`);
                if (area) {
                    area.classList.toggle('show', dialog._showTrans);
                }
                if (btn) {
                    btn.classList.toggle('active', dialog._showTrans);
                    btn.textContent = dialog._showTrans ? '🙈 隐藏中文' : '🇨🇳 中文';
                }
            }

            // ============================================================
            //  单词点击
            // ============================================================
            function handleWordClick(word, event) {
                hideWordPopup();

                const cleanWord = word.toLowerCase().replace(/[^a-z']/g, '');
                if (cleanWord.length === 0) return;

                // 播放单词发音 (使用女声)
                speakText(cleanWord, 'female');

                const vocab = VOCAB[cleanWord];
                if (vocab) {
                    popupWordEn.textContent = word;
                    popupWordIpa.textContent = vocab.ipa || '';
                    popupWordZh.textContent = vocab.zh || '（无释义）';
                } else {
                    popupWordEn.textContent = word;
                    popupWordIpa.textContent = '（无音标）';
                    popupWordZh.textContent = '（无释义）';
                }

                wordPopup.style.display = 'block';

                if (wordPopupTimeout) clearTimeout(wordPopupTimeout);
                wordPopupTimeout = setTimeout(() => {
                    hideWordPopup();
                }, 6000);

                event.stopPropagation();
            }

            function hideWordPopup() {
                wordPopup.style.display = 'none';
                if (wordPopupTimeout) {
                    clearTimeout(wordPopupTimeout);
                    wordPopupTimeout = null;
                }
            }

            document.addEventListener('click', function(e) {
                if (wordPopup.style.display === 'block' && !wordPopup.contains(e.target) && !e.target.closest(
                        '.word')) {
                    hideWordPopup();
                }
            });

            closePopupBtn.addEventListener('click', function(e) {
                e.stopPropagation();
                hideWordPopup();
            });

            // ============================================================
            //  播放单句
            // ============================================================
            function playSingleSentence(sectionId, dialogIdx, voiceGender) {
                const section = sections[sectionId];
                if (!section) return;
                const dialog = section.dialogues[dialogIdx];
                if (!dialog) return;

                const btn = document.querySelector(
                    `.play-audio[data-section="${sectionId}"][data-dialog="${dialogIdx}"]`);

                if (isPlayingAll) {
                    showToast('⏹ 请先停止全部播放。', '');
                    return;
                }

                if (btn && btn.classList.contains('playing')) {
                    window.speechSynthesis.cancel();
                    btn.textContent = '🔊 播放';
                    btn.classList.remove('playing');
                    setStatus('就绪', false);
                    return;
                }

                window.speechSynthesis.cancel();
                document.querySelectorAll('.play-audio').forEach(b => {
                    b.textContent = '🔊 播放';
                    b.classList.remove('playing');
                });

                if (btn) {
                    btn.textContent = '⏹ 停止';
                    btn.classList.add('playing');
                }

                dialog._played = true;
                const shortText = dialog.text.length > 40 ? dialog.text.substring(0, 40) + '...' : dialog.text;
                const genderLabel = voiceGender === 'female' ? '👩 乘务员' : '👨 旅客';
                setStatus(`🔊 ${genderLabel}: ${shortText}`, true);

                speakText(dialog.text, voiceGender, function() {
                    if (btn) {
                        btn.textContent = '🔊 播放';
                        btn.classList.remove('playing');
                    }
                    if (!isPlayingAll) {
                        setStatus('就绪', false);
                    }
                    updateStatusText();
                });
            }

            // ============================================================
            //  播放全部对话
            // ============================================================
            function playAllDialog() {
                if (isPlayingAll) {
                    stopAll();
                    return;
                }

                const section = sections[currentSection];
                if (!section) return;

                window.speechSynthesis.cancel();

                isPlayingAll = true;
                currentSentenceIndex = 0;
                setButtonsEnabled(true);
                setStatus(`▶️ 播放全部对话 (${section.title})...`, true);
                playAllBtn.textContent = '⏹ 停止播放';

                document.querySelectorAll('.play-audio').forEach(btn => {
                    btn.textContent = '🔊 播放';
                    btn.classList.remove('playing');
                });

                playNextSentence();
            }

            function playNextSentence() {
                const section = sections[currentSection];
                if (!section || !isPlayingAll || currentSentenceIndex >= section.dialogues.length) {
                    finishAllPlay();
                    return;
                }

                const dialog = section.dialogues[currentSentenceIndex];
                const voiceGender = dialog.speaker === 'crew' ? 'female' : 'male';
                const btn = document.querySelector(
                    `.play-audio[data-section="${currentSection}"][data-dialog="${currentSentenceIndex}"]`);

                if (btn) {
                    btn.textContent = '⏹ 停止';
                    btn.classList.add('playing');
                }

                const total = section.dialogues.length;
                const genderLabel = voiceGender === 'female' ? '👩' : '👨';
                setStatus(`▶️ ${genderLabel} (${currentSentenceIndex+1}/${total}): ${dialog.text.substring(0, 30)}...`, true);
                updateProgress(currentSentenceIndex + 1, total);

                dialog._played = true;

                speakText(dialog.text, voiceGender, function() {
                    if (btn) {
                        btn.textContent = '🔊 播放';
                        btn.classList.remove('playing');
                    }
                    currentSentenceIndex++;
                    if (isPlayingAll && currentSentenceIndex < section.dialogues.length) {
                        playAllTimeout = setTimeout(function() {
                            playNextSentence();
                        }, 600);
                    } else if (currentSentenceIndex >= section.dialogues.length) {
                        finishAllPlay();
                    }
                });
            }

            function finishAllPlay() {
                isPlayingAll = false;
                setButtonsEnabled(false);
                setStatus('✅ 全部播放完成', false);
                playAllBtn.textContent = '▶️ 播放全部对话';
                if (playAllTimeout) {
                    clearTimeout(playAllTimeout);
                    playAllTimeout = null;
                }
                document.querySelectorAll('.play-audio').forEach(btn => {
                    btn.textContent = '🔊 播放';
                    btn.classList.remove('playing');
                });
                const section = sections[currentSection];
                if (section) {
                    updateProgress(section.dialogues.length, section.dialogues.length);
                }
                updateStatusText();
                showToast('✅ 全部对话播放完成！', 'success');
            }

            function stopAll() {
                window.speechSynthesis.cancel();
                isPlayingAll = false;
                if (playAllTimeout) {
                    clearTimeout(playAllTimeout);
                    playAllTimeout = null;
                }
                setButtonsEnabled(false);
                setStatus('⏹ 已停止', false);
                playAllBtn.textContent = '▶️ 播放全部对话';
                document.querySelectorAll('.play-audio').forEach(btn => {
                    btn.textContent = '🔊 播放';
                    btn.classList.remove('playing');
                });
                const section = sections[currentSection];
                if (section) {
                    updateProgress(0, section.dialogues.length);
                }
            }

            // ============================================================
            //  理解问题
            // ============================================================
            function handleQuestionAnswer(sectionId, qidx, optidx) {
                const section = sections[sectionId];
                if (!section) return;
                const q = section.questions[qidx];
                if (!q) return;
                if (q._answered) return;

                q._answered = true;
                q._selected = optidx;
                q._correct = (optidx === q.correct);

                const qItem = document.querySelector(`.question-item[data-qidx="${qidx}"]`);
                if (!qItem) return;

                const options = qItem.querySelectorAll('.opt-btn');
                options.forEach((btn, oi) => {
                    btn.classList.add('disabled');
                    if (oi === q.correct) btn.classList.add('correct');
                    if (oi === optidx && oi !== q.correct) btn.classList.add('wrong');
                });

                const feedback = document.getElementById(`qfb-${sectionId}-${qidx}`);
                if (feedback) {
                    feedback.className = 'q-feedback show ' + (q._correct ? 'fb-correct' : 'fb-wrong');
                    feedback.textContent = q._correct ? '✅ 回答正确！' : '❌ 回答错误，正确答案是：' + q.options[q.correct];
                }

                if (q._correct) {
                    showToast('✅ 回答正确！', 'success');
                } else {
                    showToast('❌ 再想想哦！', '');
                }
            }

            // ============================================================
            //  切换环节
            // ============================================================
            function switchSection(sectionId) {
                if (isPlayingAll) {
                    stopAll();
                }
                currentSection = sectionId;
                document.querySelectorAll('.sec-btn').forEach((btn, idx) => {
                    btn.classList.toggle('active', idx === sectionId);
                });
                renderSection(sectionId);
                const section = sections[sectionId];
                if (section) {
                    updateProgress(0, section.dialogues.length);
                }
                setStatus('就绪', false);
            }

            // ============================================================
            //  初始化
            // ============================================================
            function init() {
                // 初始化语音引擎
                initVoiceEngine();

                // 渲染导航
                document.querySelectorAll('.sec-btn').forEach((btn, idx) => {
                    btn.addEventListener('click', function() {
                        switchSection(idx);
                    });
                });

                // 播放全部
                playAllBtn.addEventListener('click', playAllDialog);

                // 停止
                stopBtn.addEventListener('click', stopAll);

                // 渲染默认环节
                renderSection(0);
                const section = sections[0];
                if (section) {
                    updateProgress(0, section.dialogues.length);
                }
                setStatus('就绪', false);
                setButtonsEnabled(false);

                // 键盘快捷键
                document.addEventListener('keydown', function(e) {
                    if (e.key === 'Escape') {
                        stopAll();
                    }
                    if (e.key === 'ArrowLeft' && !e.ctrlKey && !e.metaKey) {
                        e.preventDefault();
                        const prev = (currentSection - 1 + sections.length) % sections.length;
                        switchSection(prev);
                    }
                    if (e.key === 'ArrowRight' && !e.ctrlKey && !e.metaKey) {
                        e.preventDefault();
                        const next = (currentSection + 1) % sections.length;
                        switchSection(next);
                    }
                });

                showToast('👋 欢迎！乘务员与旅客角色声音已清晰区分。', '');
                console.log('🎙️ 国风华裳客舱对话训练系统已加载');
                console.log('👩 乘务员:', femaleVoiceName);
                console.log('👨 旅客:', maleVoiceName);
                console.log('💡 左右方向键切换环节，ESC 停止播放');
            }

            if (document.readyState === 'loading') {
                document.addEventListener('DOMContentLoaded', init);
            } else {
                init();
            }

            // ============================================================
            //  暴露全局
            // ============================================================
            window.__switchSection = switchSection;
            window.__playAll = playAllDialog;
            window.__stopAll = stopAll;
            window.__state = {
                sections,
                currentSection,
                isPlayingAll,
                femaleVoice: femaleVoiceName,
                maleVoice: maleVoiceName
            };

        })();
    </script>

</body>
</html>
