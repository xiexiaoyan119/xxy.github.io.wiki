$adb shell monkey -h  
usage: monkey [-p ALLOWED_PACKAGE [-p ALLOWED_PACKAGE] ...]  
              [-c MAIN_CATEGORY [-c MAIN_CATEGORY] ...]  
              [--ignore-crashes]   
              [--ignore-timeouts]  
              [--ignore-security-exceptions]  
              [--monitor-native-crashes]   
              [--ignore-native-crashes]  
              [--kill-process-after-error]   
              [--hprof]  
              [--pct-touch PERCENT] 调整触摸事件的百分比,down-up事件  
              [--pct-motion PERCENT]   
              [--pct-trackball PERCENT] 调整轨迹事件的百分比  
              [--pct-syskeys PERCENT]调整系统按键事件的百分比  
              [--pct-nav PERCENT]   
              [--pct-majornav PERCENT]  
              [--pct-appswitch PERCENT]   
              [--pct-flip PERCENT]  
              [--pct-anyevent PERCENT]   
              [--pct-pinchzoom PERCENT]  
              [--pkg-blacklist-file PACKAGE_BLACKLIST_FILE]  
              [--pkg-whitelist-file PACKAGE_WHITELIST_FILE]  
              [--wait-dbg]   
              [--dbg-no-events]  
              [--setup scriptfile]   
              [-f scriptfile [-f scriptfile] ...]  
              [--port port]  
              [-s SEED] [-v [-v] ...]  
              [--throttle MILLISEC] [--randomize-throttle]  
              [--profile-wait MILLISEC]  
              [--device-sleep-time MILLISEC]  
              [--randomize-script]  
              [--script-log]  
              [--bugreport]  
              [--periodic-bugreport]  
              COUNT  
Monkey执行结果：  
// Event percentages:  
//   0: 15.0%　0：触摸事件百分比，即参数--pct-touch  
//   1: 10.0%　1：滑动事件百分比，即参数--pct-motion  
//   2: 2.0%　2：缩放事件百分比，即参数--pct-pinchzoom  
//   3: 15.0%　3：轨迹球事件百分比，即参数--pct-trackball  
//   4: -0.0%　4：屏幕旋转事件百分比，  
//   5: 25.0%　5：基本导航事件百分比，即参数--pct-nav  
//   6: 15.0%　6：主要导航事件百分比，即参数--pct-majornav  
//   7: 2.0%　7：系统事件百分比，即参数--pct-syskeys  
//   8: 2.0%　8：Activity启动事件百分比，即参数--pct-appswitch  
//   9: 1.0%　9：键盘翻转事件百分比，即参数--pct-flip  
//   10: 13.0%　10：其他事件百分比，即参数--pct-anyevent  

因此，若输入时，--pct-touch＝100%，则百分比会自动更新  
// Event percentages:  
//   0: 100.0%  
//   1: 0.0%  
//   2: 0.0%  
//   3: 0.0%  
//   4: -0.0%  
//   5: 0.0%  
//   6: 0.0%  
//   7: 0.0%  
//   8: 0.0%  
//   9: 0.0%  
//   10: 0.0%  