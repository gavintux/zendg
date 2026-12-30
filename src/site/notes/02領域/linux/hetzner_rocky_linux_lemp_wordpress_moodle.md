---
{"tags":["devops","git","github-actions","nginx","server"],"created":"2026-11-19T15:54:37.404+08:00","status":"completed","dg-publish":true,"permalink":"/02領域/linux/hetzner_rocky_linux_lemp_wordpress_moodle/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-20T14:28:42.862+08:00","dg-note-properties":{"tags":["devops","git","github-actions","nginx","server"],"created":"2026-11-19","status":"completed"}}
---

# Hetzner Rocky Linux：LEMP + WordPress (Multisite) + Moodle 完整部署手冊

本手冊適用於在 **Hetzner Cloud** 虛擬主機或獨立伺服器上，使用 **Rocky Linux** 架設高相容性、高安全性的 LEMP 堆疊，並同時運行 **WordPress 多站點模式 (Multisite Network)** 與 **Moodle 4.x**。
<div class="excalidraw-svg"><svg version="1.1" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1188.7774863327222 956.357978076765" width="1188.7774863327222" height="956.357978076765" class="excalidraw-svg" style="max-width: 100%; height: auto;"><!-- svg-source:excalidraw --><metadata/><defs><style class="style-fonts">      @font-face { font-family: "Excalifont"; src: url(data:font/woff2;base64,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); unicode-range: U+20-7e,U+a0-a3,U+a5-a6,U+a8-ab,U+ad-b1,U+b4,U+b6-b8,U+ba-ff,U+131,U+152-153,U+2bc,U+2c6,U+2da,U+2dc,U+304,U+308,U+2013-2014,U+2018-201a,U+201c-201e,U+2020,U+2022,U+2024-2026,U+2030,U+2039-203a,U+20ac,U+2122,U+2212; }</style></defs><rect x="0" y="0" width="1188.7774863327222" height="956.357978076765" fill="#ffffff"/><g transform="translate(190 10) rotate(0 391.27386474609375 16.25)"><text x="391.27386474609375" y="22.906" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="26px" fill="#1e40af" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Hetzner Rocky Linux：LEMP + WordPress + Moodle 部署架構圖</text></g><g transform="translate(293 48) rotate(0 289.50390625 10)"><text x="289.50390625" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#3b82f6" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Rocky Linux 9/10「Enforcing SELinux」雙層防火牆、隔離埠口與權限調教總覽</text></g><g stroke-opacity="0.3" fill-opacity="0.3" stroke-linecap="round" transform="translate(10 88) rotate(0 580 74)"><path d="M32 0 C398.56 3.88, 762.36 3.85, 1128 0 C1147.48 2.26, 1158.59 11.16, 1160 32 C1158.37 52.93, 1157.17 77.18, 1160 116 C1159.21 138.21, 1147.77 150.08, 1128 148 C818.42 153.43, 507.55 154.42, 32 148 C12.54 148.47, -3.32 137.92, 0 116 C-0.07 84.97, 3.02 62.48, 0 32 C-1.82 10.18, 7.62 0.52, 32 0" stroke="none" stroke-width="0" fill="#dbe4ff"/><path d="M32 0 C357.45 -4.12, 684.16 -3.87, 1128 0 M1128 0 C1148.88 0.2, 1160.38 9.81, 1160 32 M1160 32 C1159.93 57.51, 1160.75 79.92, 1160 116 M1160 116 C1161.84 138.09, 1148.53 146.07, 1128 148 M1128 148 C780.03 148.59, 432.36 148.27, 32 148 M32 148 C10.95 147.26, -1.34 138.22, 0 116 M0 116 C-1.67 87.24, 1.61 58.07, 0 32 M0 32 C0.31 12.39, 9.63 -0.31, 32 0" stroke="#3b82f6" stroke-width="2.5" fill="none" stroke-dasharray="8 10"/></g><g transform="translate(28 97) rotate(0 120 10)"><text x="0" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#1e40af" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">一、網路入口與雙層防火牆防護層</text></g><g stroke-linecap="round" transform="translate(34 128) rotate(0 145 47)"><path d="M23.5 0 C117.68 4.83, 214.2 4.44, 266.5 0 C282.86 0.79, 288.98 4.87, 290 23.5 C293.24 33.61, 286.83 48.59, 290 70.5 C291.98 86.24, 280.83 90.99, 266.5 94 C197.68 96.38, 132.97 93.54, 23.5 94 C5.43 90.66, 2.01 84.42, 0 70.5 C0.42 61.67, 3.38 50.67, 0 23.5 C-2.75 4.27, 11.11 1.05, 23.5 0" stroke="none" stroke-width="0" fill="#a5d8ff"/><path d="M23.5 0 C97.34 -0.94, 169.34 -1.58, 266.5 0 M23.5 0 C72.45 1.39, 123.28 1.83, 266.5 0 M266.5 0 C283.07 -1.75, 288.01 9.14, 290 23.5 M266.5 0 C283.53 -1.74, 291.33 6.23, 290 23.5 M290 23.5 C290.65 38.66, 290.81 53, 290 70.5 M290 23.5 C289.74 34.67, 291.09 46.36, 290 70.5 M290 70.5 C291.83 87.45, 280.78 92.81, 266.5 94 M290 70.5 C292.11 86.96, 284.38 94.83, 266.5 94 M266.5 94 C212.66 95.02, 156.8 96.3, 23.5 94 M266.5 94 C174.08 92.06, 80.73 92.93, 23.5 94 M23.5 94 C6.32 94.78, -1.33 87.67, 0 70.5 M23.5 94 C7.52 94.34, 1.93 86.27, 0 70.5 M0 70.5 C-0.22 58.83, 1.86 45.91, 0 23.5 M0 70.5 C0.56 55.98, -0.44 42.53, 0 23.5 M0 23.5 C-1.13 9.47, 7.85 -0.38, 23.5 0 M0 23.5 C-0.93 5.83, 7.64 1.99, 23.5 0" stroke="#1e40af" stroke-width="2" fill="none"/></g><g transform="translate(98 138) rotate(0 81 11.25)"><text x="81" y="15.858" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="18px" fill="#1e40af" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">外部瀏覽器與管理者</text></g><g transform="translate(96 168) rotate(0 94.64794158935547 10)"><text x="94.64794158935547" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">HTTP 80 / HTTPS 443</text></g><g transform="translate(91 192) rotate(0 90.48794555664062 10)"><text x="90.48794555664062" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Moodle 8080 / SSH 22</text></g><g stroke-linecap="round"><g transform="translate(328 175) rotate(0 37 0.07505705319586298)"><path d="M0 0 C21.59 0.54, 46.17 0.98, 74 0 M0 0 C19.79 -0.62, 37.76 -0.52, 74 0" stroke="#3b82f6" stroke-width="2" fill="none"/></g><g transform="translate(328 175) rotate(0 37 0.07505705319586298)"><path d="M50.4 8.26 C56.84 6.06, 66.24 4.01, 74 0 M50.4 8.26 C57.19 5.54, 62.24 3.51, 74 0" stroke="#3b82f6" stroke-width="2" fill="none"/></g><g transform="translate(328 175) rotate(0 37 0.07505705319586298)"><path d="M50.61 -8.84 C56.95 -5.89, 66.28 -2.79, 74 0 M50.61 -8.84 C57.52 -7.18, 62.51 -4.82, 74 0" stroke="#3b82f6" stroke-width="2" fill="none"/></g></g><mask/><g transform="translate(337 150) rotate(0 28 8.75)"><text x="28" y="12.334" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="14px" fill="#1e40af" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">公網請求</text></g><g stroke-linecap="round" transform="translate(406 128) rotate(0 172 47)"><path d="M23.5 0 C88.74 1.29, 154.84 1.3, 320.5 0 C336.32 1.33, 341.51 11.24, 344 23.5 C343.68 37.82, 342.2 53.18, 344 70.5 C340.85 85.59, 333.09 93.33, 320.5 94 C205.37 95.23, 85.07 98.05, 23.5 94 C9.41 94.37, 2.7 83.33, 0 70.5 C0.55 51.87, -0.24 34.18, 0 23.5 C-1.13 8.05, 4.28 -2.05, 23.5 0" stroke="none" stroke-width="0" fill="#ffd8a8"/><path d="M23.5 0 C111.97 2.31, 204.57 1.61, 320.5 0 M23.5 0 C137.57 1.46, 250.26 1.37, 320.5 0 M320.5 0 C334.66 1.25, 344.47 6.86, 344 23.5 M320.5 0 C335.26 -0.38, 342.87 8.11, 344 23.5 M344 23.5 C344.04 36.01, 344.32 51.04, 344 70.5 M344 23.5 C344.26 34.28, 343.68 45.42, 344 70.5 M344 70.5 C343.22 85.44, 336.68 94.78, 320.5 94 M344 70.5 C342.18 87.99, 334.82 93.78, 320.5 94 M320.5 94 C227.69 93.79, 136.18 92.56, 23.5 94 M320.5 94 C204.67 93.67, 90.08 94.51, 23.5 94 M23.5 94 C7.33 94.48, -1.8 85.39, 0 70.5 M23.5 94 C8.09 93.69, 1.5 87.18, 0 70.5 M0 70.5 C-0.82 61.47, 1.95 49.6, 0 23.5 M0 70.5 C-1.13 55.45, -0.72 42.38, 0 23.5 M0 23.5 C1.19 6.55, 8.51 0.54, 23.5 0 M0 23.5 C-0.23 9.97, 8.31 -2.24, 23.5 0" stroke="#c2410c" stroke-width="2" fill="none"/></g><g transform="translate(469 138) rotate(0 95.75993347167969 11.25)"><text x="95.75993347167969" y="15.858" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="18px" fill="#9a3412" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Hetzner Cloud Firewall</text></g><g transform="translate(506 168) rotate(0 72 10)"><text x="72" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">雲端控制台外層過濾</text></g><g transform="translate(477 192) rotate(0 107.82395935058594 10)"><text x="107.82395935058594" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">須放行 22、80、443、8080</text></g><g stroke-linecap="round"><g transform="translate(754 175) rotate(0 32 0.28323269338307)"><path d="M0 0 C19.49 0.43, 37.78 0.68, 64 0 M0 0 C15.13 1.01, 30.28 0.46, 64 0" stroke="#3b82f6" stroke-width="2" fill="none"/></g><g transform="translate(754 175) rotate(0 32 0.28323269338307)"><path d="M40.64 8.91 C47.78 6.66, 53.68 4.19, 64 0 M40.64 8.91 C46.22 7.76, 51.81 5.11, 64 0" stroke="#3b82f6" stroke-width="2" fill="none"/></g><g transform="translate(754 175) rotate(0 32 0.28323269338307)"><path d="M40.38 -8.19 C47.53 -5.23, 53.51 -2.48, 64 0 M40.38 -8.19 C46 -5.32, 51.65 -3.94, 64 0" stroke="#3b82f6" stroke-width="2" fill="none"/></g></g><mask/><g transform="translate(758 150) rotate(0 28 8.75)"><text x="28" y="12.334" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="14px" fill="#1e40af" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">外層放行</text></g><g stroke-linecap="round" transform="translate(822 128) rotate(0 162 47)"><path d="M23.5 0 C92.76 -4.79, 161.62 -4.41, 300.5 0 C315.79 1.88, 327.24 10.41, 324 23.5 C327.33 42.03, 323.57 57.77, 324 70.5 C322.93 84.94, 318.56 95.68, 300.5 94 C214.18 91.95, 129.89 89.39, 23.5 94 C6.19 90.87, 3.4 89.44, 0 70.5 C-1.02 58.68, 1.65 43.68, 0 23.5 C0.49 4.64, 4.65 2.04, 23.5 0" stroke="none" stroke-width="0" fill="#ffd8a8"/><path d="M23.5 0 C107.41 1.26, 192.4 0.38, 300.5 0 M23.5 0 C123.52 1.4, 223.52 2.36, 300.5 0 M300.5 0 C316.26 0.25, 322.93 8.58, 324 23.5 M300.5 0 C317.6 0.97, 325.02 9.98, 324 23.5 M324 23.5 C322.49 37.36, 322.9 49.08, 324 70.5 M324 23.5 C324.79 33.89, 324.27 44.49, 324 70.5 M324 70.5 C324.6 87.44, 314.58 92.74, 300.5 94 M324 70.5 C322.86 84.43, 315.87 92.74, 300.5 94 M300.5 94 C192.03 92.45, 82 91.76, 23.5 94 M300.5 94 C191.31 95.33, 84.05 96.28, 23.5 94 M23.5 94 C8.34 94.19, 1.74 87.11, 0 70.5 M23.5 94 C8.66 93.03, 1.08 88.09, 0 70.5 M0 70.5 C-1.42 50.71, -1.96 34.49, 0 23.5 M0 70.5 C-0.82 54.93, -1 40.23, 0 23.5 M0 23.5 C-0.49 7.63, 9.16 1.47, 23.5 0 M0 23.5 C0.46 9.5, 8.97 -1.87, 23.5 0" stroke="#c2410c" stroke-width="2" fill="none"/></g><g transform="translate(880 138) rotate(0 92.54692840576172 11.25)"><text x="92.54692840576172" y="15.858" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="18px" fill="#9a3412" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Rocky Linux Firewalld</text></g><g transform="translate(904 168) rotate(0 80 10)"><text x="80" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">本機第二層狀態防火牆</text></g><g transform="translate(856 192) rotate(0 123.63190460205078 10)"><text x="123.63190460205078" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">ssh / http / https / 8080/tcp</text></g><g stroke-linecap="round"><g transform="translate(984 224) rotate(0 -197.18412594349064 39)"><path d="M0 0 C0.43 11.29, -0.3 21.85, 0 34 M0 0 C-0.4 7.71, 0.79 13.8, 0 34 M0 34 C-140.62 34.61, -281.72 35.11, -394 34 M0 34 C-97.23 35.13, -194.73 35.28, -394 34 M-394 34 C-394.36 50.06, -392.15 65.45, -394 78 M-394 34 C-394.41 50.46, -395.22 67.09, -394 78" stroke="#3b82f6" stroke-width="2" fill="none"/></g><g transform="translate(984 224) rotate(0 -197.18412594349064 39)"><path d="M-403.35 58.08 C-399.94 64.97, -397.79 71.18, -394 78 M-403.35 58.08 C-401.86 62.81, -398.67 65.88, -394 78" stroke="#3b82f6" stroke-width="2" fill="none"/></g><g transform="translate(984 224) rotate(0 -197.18412594349064 39)"><path d="M-386.89 57.18 C-388.57 64.45, -391.49 70.94, -394 78 M-386.89 57.18 C-388.92 62.04, -389.25 65.31, -394 78" stroke="#3b82f6" stroke-width="2" fill="none"/></g></g><mask/><g transform="translate(718 238) rotate(0 69.4959716796875 8.75)"><text x="69.4959716796875" y="12.334" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="14px" fill="#1e40af" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">雙層驗證後導向 Nginx</text></g><g stroke-opacity="0.3" fill-opacity="0.3" stroke-linecap="round" transform="translate(10 272) rotate(0 580 175)"><path d="M32 0 C333.24 -1.21, 636.05 -1.29, 1128 0 C1152.79 -1.62, 1158.4 8.18, 1160 32 C1161.84 106.05, 1161.52 178.56, 1160 318 C1162.19 336.8, 1150.37 347.24, 1128 350 C753.6 343.7, 380.36 344.3, 32 350 C11.88 352.61, -0.56 338.73, 0 318 C6.13 245.04, 6.34 167.51, 0 32 C1.82 12.54, 13.49 -2.35, 32 0" stroke="none" stroke-width="0" fill="#e5dbff"/><path d="M32 0 C371.31 -0.54, 711.11 -1.07, 1128 0 M1128 0 C1150.14 -0.46, 1161.93 8.81, 1160 32 M1160 32 C1161.2 143.83, 1160.98 255.65, 1160 318 M1160 318 C1159.27 337.36, 1148.08 349.5, 1128 350 M1128 350 C828.93 345.64, 527.71 347.06, 32 350 M32 350 C8.76 349.5, 0.76 338.19, 0 318 M0 318 C-0.62 220.72, -1.88 125.08, 0 32 M0 32 C-0.41 10.06, 11.31 1.99, 32 0" stroke="#7c3aed" stroke-width="2.5" fill="none" stroke-dasharray="8 10"/></g><g transform="translate(28 279) rotate(0 130.89596557617188 10)"><text x="0" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#5b21b6" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">二、LEMP Web 服務與雙應用隔離層</text></g><g stroke-linecap="round" transform="translate(280 304) rotate(0 310 34)"><path d="M17 0 C224.04 1.68, 429.99 2.14, 603 0 C613.24 0.21, 616.49 2.34, 620 17 C621.81 26.56, 622.2 37.82, 620 51 C619.3 60.24, 612.01 70.4, 603 68 C408.83 66.34, 213.17 66, 17 68 C4.52 69.82, 1.92 64.15, 0 51 C-3.22 41.8, -3.14 31.14, 0 17 C0.25 7.52, 5.37 -2.1, 17 0" stroke="none" stroke-width="0" fill="#d0bfff"/><path d="M17 0 C198.61 1.03, 381.76 -0.06, 603 0 M17 0 C173.68 -0.8, 329.46 -0.65, 603 0 M603 0 C612.55 0.25, 618.21 6.05, 620 17 M603 0 C612.74 -0.28, 620.81 5.71, 620 17 M620 17 C618.78 25.16, 619.36 34.31, 620 51 M620 17 C620.65 28.13, 619.56 40.6, 620 51 M620 51 C621.11 63.6, 615.29 69.37, 603 68 M620 51 C621.29 60.45, 613.89 66.87, 603 68 M603 68 C385.35 65.82, 169.13 66.42, 17 68 M603 68 C409.09 65.84, 215.55 66.11, 17 68 M17 68 C6.18 69.13, 1.12 61.56, 0 51 M17 68 C7.26 66.16, -1.01 63.94, 0 51 M0 51 C1.08 41.65, 0.13 29.73, 0 17 M0 51 C0.81 42.07, -0.16 33.2, 0 17 M0 17 C1.27 5.57, 6.53 0.03, 17 0 M0 17 C1.39 5.18, 4.62 0.16, 17 0" stroke="#5b21b6" stroke-width="2" fill="none"/></g><g transform="translate(452 313) rotate(0 126.68392181396484 11.25)"><text x="126.68392181396484" y="15.858" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="18px" fill="#5b21b6" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Nginx 核心服務「nginx:nginx」</text></g><g transform="translate(394 342) rotate(0 188.56788635253906 10)"><text x="188.56788635253906" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">client_max_body_size 100M ｜ 全域阻擋隱藏檔 /.</text></g><g stroke-linecap="round"><g transform="translate(420 374) rotate(0 -57.5 21)"><path d="M0 0 C-35.03 12.33, -72.49 24.65, -115 42 M0 0 C-28.94 10.14, -58.27 21.96, -115 42" stroke="#1e40af" stroke-width="2" fill="none"/></g><g transform="translate(420 374) rotate(0 -57.5 21)"><path d="M-95.8 25.99 C-100.97 30.17, -108.46 34.36, -115 42 M-95.8 25.99 C-100.24 29.32, -105.02 34.48, -115 42" stroke="#1e40af" stroke-width="2" fill="none"/></g><g transform="translate(420 374) rotate(0 -57.5 21)"><path d="M-90 42.08 C-97.05 41.23, -106.36 40.38, -115 42 M-90 42.08 C-95.96 41.29, -102.22 42.33, -115 42" stroke="#1e40af" stroke-width="2" fill="none"/></g></g><mask/><g transform="translate(245 384) rotate(0 44.54096221923828 8.75)"><text x="44.54096221923828" y="12.334" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="14px" fill="#1e40af" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Port 80 路由</text></g><g stroke-linecap="round"><g transform="translate(760 374) rotate(0 57.5 21)"><path d="M0 0 C35.37 12.97, 71.5 27.95, 115 42 M0 0 C43.84 16.41, 87.68 33.32, 115 42" stroke="#15803d" stroke-width="2" fill="none"/></g><g transform="translate(760 374) rotate(0 57.5 21)"><path d="M90 42.48 C97.52 41.71, 105.38 43.35, 115 42 M90 42.48 C99.77 42.13, 109.17 42.79, 115 42" stroke="#15803d" stroke-width="2" fill="none"/></g><g transform="translate(760 374) rotate(0 57.5 21)"><path d="M95.55 26.3 C101.16 30.59, 107.28 37.3, 115 42 M95.55 26.3 C103.05 32.11, 110.34 38.96, 115 42" stroke="#15803d" stroke-width="2" fill="none"/></g></g><mask/><g transform="translate(842 384) rotate(0 53.640953063964844 8.75)"><text x="53.640953063964844" y="12.334" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="14px" fill="#15803d" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Port 8080 隔離</text></g><g stroke-linecap="round" transform="translate(34 420) rotate(0 265 48)"><path d="M24 0 C176.74 -1.79, 330.56 -1.05, 506 0 C520.27 -0.36, 529.57 4.91, 530 24 C529.96 41.49, 531.29 53.83, 530 72 C526.92 88.75, 523.66 92.73, 506 96 C408 95.53, 310.66 95.71, 24 96 C9.1 98.54, -2.07 88.55, 0 72 C-1.56 56.62, 2.54 38.61, 0 24 C-2.66 7.07, 5.74 -2.12, 24 0" stroke="none" stroke-width="0" fill="#a5d8ff"/><path d="M24 0 C175.35 1.64, 327.97 1.8, 506 0 M24 0 C172.85 -1.4, 321.54 -1.13, 506 0 M506 0 C522.08 1.75, 529.08 7.05, 530 24 M506 0 C520.06 2.07, 531.78 10.23, 530 24 M530 24 C528.49 35.49, 529.22 49.19, 530 72 M530 24 C530.09 37.39, 529.74 50.61, 530 72 M530 72 C528.05 86.25, 521.17 97.66, 506 96 M530 72 C528.25 88.86, 519.7 96.72, 506 96 M506 96 C408.66 93.91, 312.38 94.36, 24 96 M506 96 C359.94 97.77, 214.54 97.1, 24 96 M24 96 C9.02 95.45, -1.42 87.23, 0 72 M24 96 C10.26 98, -2.27 87.6, 0 72 M0 72 C-0.45 55.74, -1.27 37.06, 0 24 M0 72 C-1.05 55.77, 0.3 38.65, 0 24 M0 24 C1.31 8.49, 6.96 -0.22, 24 0 M0 24 C2.21 6.2, 6.2 1.35, 24 0" stroke="#1e40af" stroke-width="2" fill="none"/></g><g transform="translate(142 430) rotate(0 150.2909393310547 11.25)"><text x="150.2909393310547" y="15.858" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="18px" fill="#1e40af" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">WordPress 多站點網路「Multisite」</text></g><g transform="translate(102 460) rotate(0 195.9918975830078 10)"><text x="195.9918975830078" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">路徑：/var/www/html/wordpress ｜ 埠口：Port 80</text></g><g transform="translate(100 486) rotate(0 211.7998809814453 10)"><text x="211.7998809814453" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">WP_ALLOW_MULTISITE ｜ 子目錄重寫與 uploads 轉發</text></g><g stroke-linecap="round" transform="translate(616 420) rotate(0 265 48)"><path d="M24 0 C153.71 -1.24, 284.02 -3.46, 506 0 C519.92 2.41, 533.39 9.15, 530 24 C529.99 37.93, 529.81 48.94, 530 72 C530.7 88.32, 524.9 96.7, 506 96 C401.77 98.3, 299.92 100.55, 24 96 C9.35 93.81, 0.79 87.82, 0 72 C0.93 57.2, 0.13 44.22, 0 24 C0.82 9.59, 10.78 3.01, 24 0" stroke="none" stroke-width="0" fill="#b2f2bb"/><path d="M24 0 C177.3 -0.46, 330.68 0.23, 506 0 M24 0 C198 1.17, 372.64 1.26, 506 0 M506 0 C523.14 -0.25, 530.72 6.87, 530 24 M506 0 C523.15 1.44, 531.67 6.88, 530 24 M530 24 C531.07 36.38, 531.89 46.54, 530 72 M530 24 C530.09 40.99, 530.45 56.37, 530 72 M530 72 C530.31 86.25, 522.44 94.97, 506 96 M530 72 C531.76 86.48, 521.93 94.48, 506 96 M506 96 C318.19 93.73, 130.94 93.83, 24 96 M506 96 C327.03 96.09, 147.54 95.73, 24 96 M24 96 C7.02 97.92, -1.73 88.38, 0 72 M24 96 C6.04 97.56, -1.02 89.74, 0 72 M0 72 C0.8 54.87, -2.23 38.24, 0 24 M0 72 C0.81 61.14, -0.23 49.99, 0 24 M0 24 C0.19 6.54, 8.73 -0.94, 24 0 M0 24 C-1.93 7.42, 9.71 0.07, 24 0" stroke="#15803d" stroke-width="2" fill="none"/></g><g transform="translate(710 430) rotate(0 167.24696350097656 11.25)"><text x="167.24696350097656" y="15.858" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="18px" fill="#15803d" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Moodle 4.x 教學平台「隔離安全性路徑」</text></g><g transform="translate(698 460) rotate(0 178.22390747070312 10)"><text x="178.22390747070312" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">根目錄強制指向：/var/www/html/moodle/public</text></g><g transform="translate(677 486) rotate(0 207.26390075683594 10)"><text x="207.26390075683594" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">埠口：Port 8080 ｜ 資料目錄：/var/www/moodledata</text></g><g stroke-linecap="round"><g transform="translate(299 518) rotate(0 -0.03398329320157245 15)"><path d="M0 0 C-0.94 9.5, 0.81 18.51, 0 30 M0 0 C0.47 6.53, -0.36 12.84, 0 30" stroke="#5b21b6" stroke-width="2" fill="none"/></g><g transform="translate(299 518) rotate(0 -0.03398329320157245 15)"><path d="M-6.8 16.63 C-5.33 20.86, -1.84 24.7, 0 30 M-6.8 16.63 C-4.99 19.58, -4.16 22.36, 0 30" stroke="#5b21b6" stroke-width="2" fill="none"/></g><g transform="translate(299 518) rotate(0 -0.03398329320157245 15)"><path d="M6.66 16.56 C3.82 20.76, 3 24.62, 0 30 M6.66 16.56 C5.59 19.51, 3.54 22.31, 0 30" stroke="#5b21b6" stroke-width="2" fill="none"/></g></g><mask/><g stroke-linecap="round"><g transform="translate(881 518) rotate(0 0.07230132482004592 15)"><path d="M0 0 C0.68 10.55, -0.2 19.23, 0 30 M0 0 C0.48 8.05, -0.42 16.7, 0 30" stroke="#5b21b6" stroke-width="2" fill="none"/></g><g transform="translate(881 518) rotate(0 0.07230132482004592 15)"><path d="M-6.85 16.65 C-4.11 21.63, -2.57 25.2, 0 30 M-6.85 16.65 C-4.61 20.14, -3.39 24.09, 0 30" stroke="#5b21b6" stroke-width="2" fill="none"/></g><g transform="translate(881 518) rotate(0 0.07230132482004592 15)"><path d="M6.61 16.54 C5.03 21.55, 2.25 25.16, 0 30 M6.61 16.54 C5.12 20.09, 2.61 24.07, 0 30" stroke="#5b21b6" stroke-width="2" fill="none"/></g></g><mask/><g transform="translate(429 524) rotate(0 160.91586303710938 8.75)"><text x="160.91586303710938" y="12.334" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="14px" fill="#5b21b6" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">FastCGI Unix Socket：/run/php-fpm/www.sock</text></g><g stroke-linecap="round" transform="translate(34 550) rotate(0 556 31)"><path d="M15.5 0 C267.48 -8.12, 522.13 -7.08, 1096.5 0 C1104.12 1.84, 1111.28 6.55, 1112 15.5 C1110 21.27, 1110.76 31.65, 1112 46.5 C1110.33 59.99, 1106.51 64.23, 1096.5 62 C790.1 57.63, 482.25 57.35, 15.5 62 C8.76 60.54, -3.2 55.38, 0 46.5 C2.72 35.3, -1.24 24.74, 0 15.5 C-2.09 3.97, 5.98 2.99, 15.5 0" stroke="none" stroke-width="0" fill="#d0bfff"/><path d="M15.5 0 C363.84 3.01, 711.9 1.7, 1096.5 0 M15.5 0 C235.77 1.1, 455.77 1.29, 1096.5 0 M1096.5 0 C1105.83 1.25, 1113.59 6.71, 1112 15.5 M1096.5 0 C1107.64 -0.81, 1110.04 6.23, 1112 15.5 M1112 15.5 C1112.74 23.54, 1113.71 30.57, 1112 46.5 M1112 15.5 C1112.37 25.07, 1111.47 33.52, 1112 46.5 M1112 46.5 C1113.25 56.08, 1105.49 61.27, 1096.5 62 M1112 46.5 C1110.72 58.06, 1104.91 62.33, 1096.5 62 M1096.5 62 C859.54 65.66, 624.26 65.59, 15.5 62 M1096.5 62 C724.98 59.68, 353.21 60.05, 15.5 62 M15.5 62 C4.7 62.24, -0.27 57.22, 0 46.5 M15.5 62 C3.87 62.8, -2.28 56.57, 0 46.5 M0 46.5 C0.18 33.8, 1.28 21.75, 0 15.5 M0 46.5 C-0.29 37.51, 0.98 27.27, 0 15.5 M0 15.5 C0.23 4.3, 3.99 -1.19, 15.5 0 M0 15.5 C-1.12 3.28, 6.12 1.27, 15.5 0" stroke="#5b21b6" stroke-width="2" fill="none"/></g><g transform="translate(272 558) rotate(0 309.5278625488281 11.25)"><text x="309.5278625488281" y="15.858" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="18px" fill="#5b21b6" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">PHP-FPM 8.2 / 8.3「Remi Repo ｜ user/group = nginx ｜ mode 0660」</text></g><g transform="translate(169 586) rotate(0 385.1916198730469 10)"><text x="385.1916198730469" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">模組：sodium, intl, opcache, mysqlnd, gd, zip, imagick ｜ 調優：512M / 100M / max_input_vars 5000</text></g><g stroke-opacity="0.3" fill-opacity="0.3" stroke-linecap="round" transform="translate(18.77748633272222 754.357978076765) rotate(0 580 96)"><path d="M32 0 C318.11 -4.28, 601.56 -4.13, 1128 0 C1147.39 0.4, 1159.61 12.67, 1160 32 C1156.28 78.25, 1162.51 122.79, 1160 160 C1158.42 182.07, 1149.04 192.3, 1128 192 C826 185.63, 522.22 185.49, 32 192 C11.48 189.51, -2.79 183.69, 0 160 C1.07 126.31, -2.98 85.27, 0 32 C-1.2 10.94, 12.67 -1.33, 32 0" stroke="none" stroke-width="0" fill="#d3f9d8"/><path d="M32 0 C386.53 1.03, 741.55 0.48, 1128 0 M1128 0 C1151.19 1.79, 1159.32 11.06, 1160 32 M1160 32 C1159.33 67.67, 1160.36 102.25, 1160 160 M1160 160 C1161.72 183.22, 1148.56 193.74, 1128 192 M1128 192 C882.45 195.94, 638.08 196.17, 32 192 M32 192 C12.43 191.36, 0.38 182.85, 0 160 M0 160 C0.08 127.83, -0.26 93.42, 0 32 M0 32 C1.18 12.18, 9.45 -0.17, 32 0" stroke="#15803d" stroke-width="2.5" fill="none" stroke-dasharray="8 10"/></g><g transform="translate(28 668) rotate(0 88 10)"><text x="0" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#15803d" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">三、資料、安全與排程層</text></g><g stroke-linecap="round"><g transform="translate(260 614) rotate(0 0.14866448716333025 41)"><path d="M0 0 C2.01 26.87, -0.51 54.76, 0 82 M0 0 C-0.16 26.42, -1.02 51.52, 0 82" stroke="#0f766e" stroke-width="2" fill="none"/></g><g transform="translate(260 614) rotate(0 0.14866448716333025 41)"><path d="M-8.98 58.67 C-4.3 66.53, -3.89 75.34, 0 82 M-8.98 58.67 C-6.2 66.27, -4.19 72.64, 0 82" stroke="#0f766e" stroke-width="2" fill="none"/></g><g transform="translate(260 614) rotate(0 0.14866448716333025 41)"><path d="M8.12 58.35 C7.24 66.2, 2.09 75.11, 0 82 M8.12 58.35 C5.44 66.21, 1.99 72.68, 0 82" stroke="#0f766e" stroke-width="2" fill="none"/></g></g><mask/><g transform="translate(270 632.25) rotate(0 35 8.75)"><text x="0" y="12.334" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="14px" fill="#0f766e" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">資料庫連線</text></g><g stroke-linecap="round"><g transform="translate(590 696) rotate(0 0.34755427565431773 -41)"><path d="M0 0 C1.37 -26.45, 0.35 -53.38, 0 -82" stroke="#b91c1c" stroke-width="2.5" fill="none" stroke-dasharray="8 10"/></g><g transform="translate(590 696) rotate(0 0.34755427565431773 -41)"><path d="M8.93 -58.65 C6.81 -65.88, 2.88 -73.67, 0 -82" stroke="#b91c1c" stroke-width="2.5" fill="none"/></g><g transform="translate(590 696) rotate(0 0.34755427565431773 -41)"><path d="M-8.16 -58.37 C-4.71 -65.84, -3.06 -73.72, 0 -82" stroke="#b91c1c" stroke-width="2.5" fill="none"/></g></g><mask/><g transform="translate(600 632.25) rotate(0 63 8.75)"><text x="0" y="12.334" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="14px" fill="#b91c1c" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">強制標籤與網路放行</text></g><g stroke-linecap="round"><g transform="translate(966 696) rotate(0 0.005030838543007121 -41)"><path d="M0 0 C-0.23 -26.45, 0.25 -54.87, 0 -82" stroke="#b45309" stroke-width="2.5" fill="none" stroke-dasharray="8 10"/></g><g transform="translate(966 696) rotate(0 0.005030838543007121 -41)"><path d="M8.61 -58.53 C5.33 -65.77, 2.99 -75.02, 0 -82" stroke="#b45309" stroke-width="2.5" fill="none"/></g><g transform="translate(966 696) rotate(0 0.005030838543007121 -41)"><path d="M-8.49 -58.48 C-6.16 -65.8, -2.9 -75.07, 0 -82" stroke="#b45309" stroke-width="2.5" fill="none"/></g></g><mask/><g transform="translate(976 632.25) rotate(0 42.81898498535156 8.75)"><text x="0" y="12.334" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="14px" fill="#92400e" text-anchor="start" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">CLI 排程觸發</text></g><g stroke-linecap="round" transform="translate(34 700) rotate(0 176 68)"><path d="M32 0 C130.62 -0.7, 231.96 1.92, 320 0 C344.83 -3.16, 350.99 9.34, 352 32 C353.87 60.26, 354.05 81.32, 352 104 C351.73 123.7, 339.04 136.52, 320 136 C212.35 138.06, 108.97 136.69, 32 136 C9.55 137.73, 2.87 121.88, 0 104 C-0.48 85.95, 1.89 64.6, 0 32 C-1.52 9.21, 7.36 0.9, 32 0" stroke="none" stroke-width="0" fill="#c3fae8"/><path d="M32 0 C125.46 0.64, 221.66 1.42, 320 0 M32 0 C117.29 -1.86, 203.36 -1.65, 320 0 M320 0 C343.25 0.75, 352.1 10.7, 352 32 M320 0 C340.28 0.91, 350.91 10.57, 352 32 M352 32 C350.28 45.33, 351.49 62.46, 352 104 M352 32 C352.73 53.08, 353.29 76.1, 352 104 M352 104 C352.45 125.56, 339.47 136.87, 320 136 M352 104 C351.19 126.93, 339.79 135.94, 320 136 M320 136 C251.17 137.84, 183.77 136.76, 32 136 M320 136 C208.66 137.04, 98.25 136.6, 32 136 M32 136 C8.71 137.03, 0.88 126.87, 0 104 M32 136 C10.42 135.6, -2.28 125.21, 0 104 M0 104 C-0.13 89.65, -1.1 71.01, 0 32 M0 104 C-0.24 84.92, 0.95 64.24, 0 32 M0 32 C-0.84 12.45, 9.35 1.84, 32 0 M0 32 C0.16 8.69, 9.77 1.18, 32 0" stroke="#0f766e" stroke-width="2" fill="none"/></g><g transform="translate(99 710) rotate(0 107.99995422363281 11.25)"><text x="107.99995422363281" y="15.858" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="18px" fill="#0f766e" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">MariaDB 11.4 LTS 資料庫</text></g><g transform="translate(102 742) rotate(0 105.33592224121094 10)"><text x="105.33592224121094" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">utf8mb4 ｜ Barracuda 格式</text></g><g transform="translate(79 770) rotate(0 127.43189239501953 10)"><text x="127.43189239501953" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">buffer_pool 512M ｜ packet 64M</text></g><g transform="translate(87 798) rotate(0 119.13593292236328 10)"><text x="119.13593292236328" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">雙庫隔離：wordpress 與 moodle</text></g><g stroke-linecap="round" transform="translate(414 700) rotate(0 176 68)"><path d="M32 0 C102.22 -5.3, 168.7 -2.38, 320 0 C344.39 -1.5, 352.17 7.45, 352 32 C348.67 45.46, 350.55 65.32, 352 104 C351.06 126.76, 338.79 132.48, 320 136 C226.35 133.49, 131.25 136.68, 32 136 C8.06 137.22, 1.05 128.17, 0 104 C-3.84 84.39, 1.41 61.66, 0 32 C-2.57 12.37, 10.06 1.91, 32 0" stroke="none" stroke-width="0" fill="#ffc9c9"/><path d="M32 0 C127.27 -0.28, 222.65 0.89, 320 0 M32 0 C94.06 0.09, 155.31 0.65, 320 0 M320 0 C340.58 1.25, 352.15 11.47, 352 32 M320 0 C340.7 1.27, 354.23 12.13, 352 32 M352 32 C353.44 58.59, 350.75 90.42, 352 104 M352 32 C351.28 55.21, 351.22 79.58, 352 104 M352 104 C350.27 124.56, 341.06 136.51, 320 136 M352 104 C350.98 126.26, 339.12 136.6, 320 136 M320 136 C211.47 134.73, 105.52 135.16, 32 136 M320 136 C256.22 136.26, 192.63 136.12, 32 136 M32 136 C10.22 134.12, -1.51 126.3, 0 104 M32 136 C10.9 135.05, -1.87 124.43, 0 104 M0 104 C0.16 82.2, 0.43 64.8, 0 32 M0 104 C-0.79 88.65, -1.09 72.44, 0 32 M0 32 C-0.24 10.01, 12.56 -0.06, 32 0 M0 32 C0.74 9.07, 11.85 0.72, 32 0" stroke="#b91c1c" stroke-width="2" fill="none"/></g><g transform="translate(488 710) rotate(0 100.62897491455078 11.25)"><text x="100.62897491455078" y="15.858" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="18px" fill="#b91c1c" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">SELinux 與權限深度調教</text></g><g transform="translate(459 742) rotate(0 118.47193145751953 10)"><text x="118.47193145751953" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Enforcing ｜ chown nginx:nginx</text></g><g transform="translate(469 770) rotate(0 120.2719497680664 10)"><text x="120.2719497680664" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">setsebool：網路與 DB 連線放行</text></g><g transform="translate(452 798) rotate(0 134.52792358398438 10)"><text x="134.52792358398438" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">rw 標籤：wp-content / moodledata</text></g><g stroke-linecap="round" transform="translate(784.4910564728839 701.462914388787) rotate(0 176 68)"><path d="M32 0 C126.01 -2.08, 220.63 1.14, 320 0 C343.94 0.15, 353.34 12.76, 352 32 C350.67 52.25, 354.25 78.11, 352 104 C350.39 122.61, 338.55 135.63, 320 136 C234.91 136.74, 153.53 139.05, 32 136 C13.78 136.71, -0.77 127.26, 0 104 C2.59 82.83, 3.51 58.73, 0 32 C3.58 8.32, 12.77 2.93, 32 0" stroke="none" stroke-width="0" fill="#fff3bf"/><path d="M32 0 C129.08 1.81, 223.65 0.36, 320 0 M32 0 C126.93 2.03, 222.46 1.43, 320 0 M320 0 C341.91 1.75, 352.2 12.24, 352 32 M320 0 C341.11 1.64, 352.95 9.09, 352 32 M352 32 C351.16 61.44, 352.58 85.57, 352 104 M352 32 C353.27 57.35, 352.6 83.06, 352 104 M352 104 C352.09 123.55, 342.64 136.15, 320 136 M352 104 C350.78 125.59, 343.06 137.26, 320 136 M320 136 C232.39 135.97, 142.47 134.87, 32 136 M320 136 C244.68 136.98, 170.31 137.15, 32 136 M32 136 C11.72 135.21, 0.11 125.73, 0 104 M32 136 C11.37 134.5, -1.45 123.66, 0 104 M0 104 C0.46 78.76, -2.04 54.59, 0 32 M0 104 C0.1 77.98, 0.31 51.85, 0 32 M0 32 C0.36 11.58, 11.77 -1.96, 32 0 M0 32 C1.32 9.44, 9.34 0.26, 32 0" stroke="#b45309" stroke-width="2" fill="none"/></g><g transform="translate(886 710) rotate(0 82.5479736328125 11.25)"><text x="82.5479736328125" y="15.858" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="18px" fill="#92400e" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">Crond 日常定時排程</text></g><g transform="translate(880 742) rotate(0 83.30394744873047 10)"><text x="83.30394744873047" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">每 15 分：wp-cron.php</text></g><g transform="translate(849 770) rotate(0 106.38391876220703 10)"><text x="106.38391876220703" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">每 1 分：moodle cli/cron.php</text></g><g transform="translate(846 798) rotate(0 116.67194366455078 10)"><text x="116.67194366455078" y="14.096" font-family="Excalifont, Xiaolai, sans-serif, Segoe UI Emoji" font-size="16px" fill="#374151" text-anchor="middle" style="white-space: pre;" direction="ltr" dominant-baseline="alphabetic">/etc/crontab「以 nginx 執行」</text></g></svg></div>
---

## 目錄
1. [架構規劃與版本相容性需求](#1-架構規劃與版本相容性需求)
2. [Hetzner 伺服器初始化與基礎防護](#2-hetzner-伺服器初始化與基礎防護)
3. [安裝與配置 MariaDB 11.4 LTS](#3-安裝與配置-mariadb-114-lts)
4. [安裝與配置 PHP 8.2 / 8.3 與必要擴充模組](#4-安裝與配置-php-82--83-與必要擴充模組)
5. [安裝與配置 Nginx 核心服務](#5-安裝與配置-nginx-核心服務)
6. [部署 WordPress 多站點模式 (Multisite)](#6-部署-wordpress-多站點模式-multisite)
7. [部署 Moodle 4.x (隔離埠口與安全性路徑)](#7-部署-moodle-4x-隔離埠口與安全性路徑)
8. [SELinux 與權限深度調教重點](#8-selinux-與權限深度調教重點)
9. [日常維護與 Cron 定時任務](#9-日常維護與-cron-定時任務)

---

## 1. 架構規劃與版本相容性需求

| 元件 | 推薦版本 | 說明 |
| :--- | :--- | :--- |
| **作業系統** | Rocky Linux 9 / 10 | 企業級 RHEL 衍生發行版，預設啟用強制 SELinux |
| **Web 伺服器** | Nginx (Mainline 或 Stable) | 高併發處理靜態資源與反向代理 |
| **資料庫** | MariaDB 11.4 LTS | Moodle 4.x 嚴格要求 MariaDB $\ge$ 10.6.7（且支援 11.4） |
| **PHP 運行環境** | PHP 8.2 或 8.3 (Remi Repo) | 同時兼顧 WordPress 最新版與 Moodle 4.4+ 的相容支援 |
| **WordPress** | 根目錄 `/` 或特定子目錄 | 啟用 Sub-directory / Sub-domain 多站點網路 |
| **Moodle** | 獨立埠口 (Port 8080) 或獨立子網域 | 根目錄必須指向 `public/` 目錄，避免全域洩漏安全性檢查報錯 |

---

## 2. Hetzner 伺服器初始化與基礎防護

### 2.1 系統更新與基礎工具安裝
以 SSH 登入 Hetzner 實例後，更新所有既有套件：

```bash
sudo dnf update -y
sudo dnf install -y epel-release vim curl wget tar bzip2 unzip git firewalld policycoreutils-python-utils
```

### 2.2 防火牆設定 (Firewalld)
啟用 Rocky Linux 內建防火牆，並放行 HTTP、HTTPS 及後續 Moodle 預計使用的連接埠：

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

> **注意：安全防護備註**  
> Hetzner 控制台內建「Cloud Firewall」，建議搭配伺服器本機的 `firewalld` 雙層過濾。若 Hetzner 防火牆未放行 8080 埠口，外部連線將無法觸達本機。

---

## 3. 安裝與配置 MariaDB 11.4 LTS

Moodle 4.x 對資料庫版本與字元集有嚴格規範。Rocky Linux 內建 AppStream 的 MariaDB 版本往往過舊，因此我們直接引入 MariaDB 官方 Repository。

### 3.1 引入 MariaDB 11.4 官方儲存庫
使用 `vim` 建立官方套件來源：

```bash
sudo vim /etc/yum.repos.d/mariadb.repo
```

在 `vim` 中按 `i` 進入編輯模式，貼上以下內容：

```ini
[mariadb]
name = MariaDB
baseurl = https://rpm.mariadb.org/11.4/rhel/$releasever/$basearch
module_hotfixes = 1
gpgkey = https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck = 1
```

按 `Esc`，輸入 `:wq` 儲存並離開。

### 3.2 安裝並啟動 MariaDB
```bash
sudo dnf clean all
sudo dnf install -y MariaDB-server MariaDB-client
sudo systemctl enable --now mariadb
```

### 3.3 初始化安全設定
執行安全初始化腳本，設定 Root 密碼並移除測試庫：

```bash
sudo mariadb-secure-installation
```
*(依序依照指示設定強密碼，並移除 anonymous users、禁止 remote root 登入、刪除 test 資料庫。)*

### 3.4 配置 Moodle 必備資料庫參數
Moodle 要求資料庫必須支援 Barracuda 格式與全字元 UTF-8（`utf8mb4`）。

```bash
sudo vim /etc/my.cnf.d/server.cnf
```

在 `[mysqld]` 區段下方加入以下參數：

```ini
[mysqld]
innodb_file_per_table = 1
innodb_large_prefix = 1
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
innodb_buffer_pool_size = 512M
max_allowed_packet = 64M
```

按 `Esc`，輸入 `:wq` 儲存離開，並重新啟動資料庫：

```bash
sudo systemctl restart mariadb
```

### 3.5 建立 WordPress 與 Moodle 資料庫
登入 MariaDB 控制台：

```bash
sudo mariadb -u root -p
```

在 SQL 提示字元下執行（請自行替換 `YourSecurePasswordHere`）：

```sql
-- 建立 WordPress 資料庫與使用者
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_520_ci;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'Wp_Password_123!';
GRANT ALL ON wordpress.* TO 'wp_user'@'localhost';

-- 建立 Moodle 資料庫與使用者
CREATE DATABASE moodle DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'moodle_user'@'localhost' IDENTIFIED BY 'Moodle_Password_123!';
GRANT ALL ON moodle.* TO 'moodle_user'@'localhost';

FLUSH PRIVILEGES;
EXIT;
```

---

## 4. 安裝與配置 PHP 8.2 / 8.3 與必要擴充模組

WordPress 與 Moodle 皆需要特定的 PHP 擴充模組（特別是 Moodle 必須的 `sodium`, `intl`, `max_input_vars` 等）。

### 4.1 啟用 Remi PHP 儲存庫
```bash
sudo dnf install -y https://rpms.remirepo.net/enterprise/remi-release-9.rpm
sudo dnf module reset php -y
sudo dnf module enable php:remi-8.2 -y
```
*(若需使用 PHP 8.3，可將指令改為 `sudo dnf module enable php:remi-8.3 -y`)*

### 4.2 安裝 PHP-FPM 及所有必要模組
```bash
sudo dnf install -y php-fpm php-cli php-mysqlnd php-gd php-xml php-mbstring \
php-zip php-soap php-intl php-opcache php-curl php-sodium php-bcmath php-imagick
```

### 4.3 調整 php.ini 全域設定
針對 Moodle 表單與大型檔案上傳調優：

```bash
sudo vim /etc/php.ini
```

搜尋並修改下列參數（在 `vim` 普通模式下可按 `/` 搜尋關鍵字）：

```ini
memory_limit = 512M
upload_max_filesize = 100M
post_max_size = 100M
max_execution_time = 300
max_input_vars = 5000
date.timezone = Asia/Taipei
```

### 4.4 設定 PHP-FPM 連線池（Pool）權限
在 Rocky Linux 中，Nginx 與 PHP-FPM 預設的使用者分工不同。為了與 Nginx 協同運作，需將運行權限指定給 `nginx` 使用者。

```bash
sudo vim /etc/php-fpm.d/www.conf
```

將以下設定修改或確認：

```ini
user = nginx
group = nginx
listen = /run/php-fpm/www.sock
listen.owner = nginx
listen.group = nginx
listen.mode = 0660
```

啟動並啟用 PHP-FPM：

```bash
sudo systemctl enable --now php-fpm
```

---

## 5. 安裝與配置 Nginx 核心服務

```bash
sudo dnf install -y nginx
sudo systemctl enable --now nginx
```

---

## 6. 部署 WordPress 多站點模式 (Multisite)

### 6.1 下載並配置 WordPress 檔案
```bash
sudo mkdir -p /var/www/html/wordpress
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -zxvf latest.tar.gz
sudo cp -r wordpress/* /var/www/html/wordpress/
```

### 6.2 建立與設定 wp-config.php
```bash
cd /var/www/html/wordpress
sudo cp wp-config-sample.php wp-config.php
sudo vim wp-config.php
```

填寫資料庫連線資訊：

```php
define( 'DB_NAME', 'wordpress' );
define( 'DB_USER', 'wp_user' );
define( 'DB_PASSWORD', 'Wp_Password_123!' );
define( 'DB_HOST', 'localhost' );
define( 'DB_CHARSET', 'utf8mb4' );
define( 'DB_COLLATE', '' );

// 啟用多站點網路 (WP Multisite) 核心支援開關
define( 'WP_ALLOW_MULTISITE', true );
```

### 6.3 建立 WordPress Nginx 設定檔 (Port 80)
```bash
sudo vim /etc/nginx/conf.d/wordpress.conf
```

寫入針對 **WordPress 多站點（子目錄 Sub-directory 模式）相容的重寫規則**：

```nginx
server {
    listen 80;
    server_name _; # 或填寫您的 WordPress 網域名稱

    root /var/www/html/wordpress;
    index index.php index.html index.htm;

    client_max_body_size 100M;

    # 全域阻擋隱藏檔案存取
    location ~ /\. {
        deny all;
    }

    # WordPress 多站點（子目錄）專用重寫規則
    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    # 針對多站點 uploads 虛擬路徑的靜態資源重定向
    location ~ ^(/[^/]+)?/files/(.+) {
        try_files /wp-content/blogs.dir/$blogid/files/$2 /wp-includes/ms-files.php?file=$2;
        access_log off;
        log_not_found off;
        expires max;
    }

    # 子目錄多站點靜態資源轉發
    if (!-e $request_filename) {
        rewrite ^/[_0-9a-zA-Z-]+(/wp-(content|admin|includes).*) $1 last;
        rewrite ^/[_0-9a-zA-Z-]+(/.*\.php)$ $1 last;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/run/php-fpm/www.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_read_timeout 300;
    }
}
```

---

## 7. 部署 Moodle 4.x (隔離埠口與安全性路徑)

> **重要安全架構說明：Moodle 4.x 根目錄限制**  
> Moodle 4.x 要求網頁伺服器的 Document Root **不得** 直接指向程式庫根目錄，必須指向其子目錄 `/public`。此外，為了避免與 WordPress 產生路徑衝突，建議將 Moodle 部署在獨立埠口（如 `8080`）或獨立子網域。

### 7.1 下載 Moodle
```bash
sudo mkdir -p /var/www/html/moodle
sudo mkdir -p /var/www/moodledata
cd /tmp
wget https://download.moodle.org/download.php/direct/stable404/moodle-latest-404.tgz -O moodle.tgz
tar -zxvf moodle.tgz
sudo cp -r moodle/* /var/www/html/moodle/
```

### 7.2 建立 Moodle Nginx 設定檔 (Port 8080)
```bash
sudo vim /etc/nginx/conf.d/moodle.conf
```

寫入完整設定內容：

```nginx
server {
    listen 8080;
    server_name _; # 或填寫您的 Moodle 網域名稱

    # 關鍵：指向 public 目錄符合安全標準
    root /var/www/html/moodle/public;
    index index.php index.html index.htm;

    client_max_body_size 100M;

    # 路由導向
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # FastCGI 處理 Moodle 複雜的路由請求
    location ~ [^/]\.php(/|$) {
        fastcgi_split_path_info ^(.+?\.php)(/.*)$;
        if (!-f $document_root$fastcgi_script_name) {
            return 404;
        }
        fastcgi_pass unix:/run/php-fpm/www.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
        fastcgi_read_timeout 300;
    }

    location ~ /\. {
        deny all;
    }
}
```

---

## 8. SELinux 與權限深度調教重點

在 Rocky Linux / RHEL 架構下，最常見的 `500 Internal Server Error` 或 `Permission Denied` 幾乎都是由 **檔案權限** 與 **SELinux 標籤** 引起的。

### 8.1 檔案與目錄所有權配置
```bash
# WordPress 權限
sudo chown -R nginx:nginx /var/www/html/wordpress
sudo find /var/www/html/wordpress -type d -exec chmod 755 {} \;
sudo find /var/www/html/wordpress -type f -exec chmod 644 {} \;

# Moodle 程式碼與數據目錄權限
sudo chown -R nginx:nginx /var/www/html/moodle
sudo chown -R nginx:nginx /var/www/moodledata
sudo chmod -R 775 /var/www/moodledata
```

### 8.2 SELinux 安全標籤與規則配置 (不可跳過)
Rocky Linux 預設開啟強制模式（Enforcing）。若未放行網路連線與設定正確上下文，網頁將無法連線資料庫或對目錄進行寫入。

```bash
# 允許 Nginx 與 PHP 發送網路請求 (用於外掛更新、下載語言包等)
sudo setsebool -P httpd_can_network_connect 1
sudo setsebool -P httpd_can_network_connect_db 1

# 設定 WordPress 內容與上傳目錄的 SELinux 標籤
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/wordpress/wp-content(/.*)?"
sudo restorecon -Rv /var/www/html/wordpress/wp-content

# 設定 Moodle 專用資料目錄 moodledata 的寫入標籤
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/moodledata(/.*)?"
sudo restorecon -Rv /var/www/moodledata

# 設定 Moodle 本體設定檔允許動態建立
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/moodle/config.php"
sudo restorecon -v /var/www/html/moodle/config.php 2>/dev/null || true
```

### 8.3 測試 Nginx 配置並重啟
```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl restart php-fpm
```

---

## 9. 日常維護與 Cron 定時任務

WordPress 與 Moodle 均高度依賴定時排程執行排隊信件、快取清除與備份任務。

```bash
sudo vim /etc/crontab
```

在檔案末尾加入以下排程：

```ini
# 每小時執行一次 WordPress 排程工作 (避免依賴訪客點擊觸發)
*/15 * * * * nginx /usr/bin/php /var/www/html/wordpress/wp-cron.php >/dev/null 2>&1

# 每分鐘執行一次 Moodle 後台排程維護
* * * * * nginx /usr/bin/php /var/www/html/moodle/admin/cli/cron.php >/dev/null 2>&1
```

儲存離開後，重啟 Crond 服務：

```bash
sudo systemctl restart crond
```

---

## 結語與驗證

1. **WordPress 驗證**：在瀏覽器中造訪 `http://<您的伺服器IP>/` 完成基本站點安裝，接著進入後台「工具」>「網路設定」正式啟動多站點網路。
2. **Moodle 驗證**：在瀏覽器中造訪 `http://<您的伺服器IP>:8080/`，系統將引導進入環境檢測畫面，由於環境擴充與資料庫均已調優，檢測將全數亮起綠燈。