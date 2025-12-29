# CalendarAppAndroid (课程作业示例工程)

这是一个 **Android 原生（Kotlin + Jetpack Compose）** 的日历应用示例项目，包含：

- 月视图 / 周视图 / 日视图（示例版：日视图以当天列表为主，时间轴可继续扩展）
- 日程：新增 / 编辑 / 查看 / 删除（Room 持久化）
- 日程提醒：AlarmManager + BroadcastReceiver + Notification（支持多提醒，如 10/30/60 分钟前）
- Android 13+ 自动请求通知权限；Android 12+ 若未开启“精确闹钟”，提醒会降级为窗口提醒

## 如何运行
1. 用 Android Studio 打开本工程根目录 `CalendarAppAndroid`
2. 等待 Gradle Sync 完成
3. 运行到模拟器或真机（建议 Android 13+ 以便测试通知权限）

## 注意
- 本 zip 内的 `gradle-wrapper.jar` 为占位文件（因为离线环境无法内置）。Android Studio 通常会使用本地 Gradle 进行同步。
  如果命令行运行 wrapper 失败，请在 Android Studio 中执行 **File > New > New Project** 方式生成 wrapper，
  或手动在工程根目录执行 `gradle wrapper`（你的电脑需要装好 Gradle）。

## 课程报告可写的技术点
- Room + MVVM + Compose Navigation
- 提醒：AlarmManager setExactAndAllowWhileIdle；Android 12+ 精确闹钟权限兼容策略；Android 8+ 通知渠道；Android 13+ 通知权限
- iCalendar 导入导出/订阅/农历可在此工程基础上扩展模块实现
