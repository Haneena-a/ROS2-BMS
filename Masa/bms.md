# دليل الإعداد والتشغيل الموحّد — مشروع BMS والروبوت المتحرك (`bms_world5.sdf`)

يوضح هذا الدليل خطوات تثبيت البيئة، تشغيل عالم المحاكاة في Gazebo Harmonic، اختبار حركة الروبوت وحساساته، والتحكم بعناصر نظام إدارة المباني (المصابيح، الإنذارات، والإشغال).

---

## 1. المتطلبات الأساسية
* **نظام التشغيل:** Ubuntu 24.04 + ROS 2 Jazzy.
* **المحاكي:** Gazebo Harmonic (`gz sim`).

للتأكد من وجود Gazebo على الجهاز:
```bash
gz sim --version
```

في حال لم يكن مثبّتاً، يُثبّت بالأمر التالي:
```bash
sudo apt update && sudo apt install -y ros-jazzy-ros-gz
```

---

## 2. تشغيل المشهد
1. تأكدي من وجود ملف `bms_world5.sdf` داخل مجلد المشروع (مثلاً `~/bms_gazebo/`).
2. *(اختياري)* فحص سلامة بنية XML قبل التشغيل:
   ```bash
   python3 -c "import xml.etree.ElementTree as ET; ET.parse('bms_world5.sdf'); print('XML OK!')"
   ```
3. تشغيل العالم مباشرةً في وضع التشغيل التلقائي (`-r`):
   ```bash
   gz sim -r bms_world5.sdf
   ```

> **ملاحظة مهمة:** تجنّبي الضغط على زر **Reset World (↺)** أثناء اختبار الروبوت لأنه قد يجمّد إضافة `DiffDrive`. لإعادة الروبوت والمشهد من البداية، أغلقي المحاكي وشغّليه مجدداً عبر:
> ```bash
> pkill -9 -f "gz sim"
> gz sim -r bms_world5.sdf
> ```

---

## 3. الأسماء والمواضيع الموحدة (للربط البرمجي)

* **اسم العالم الداخلي (World Name):** `bms_world`

### أ. مواضيع الروبوت (`maintenance_robot`)
| الموضوع (Topic) | الوظيفة | نوع الرسالة |
| :--- | :--- | :--- |
| `/cmd_vel` | التحكم بالسرعة الخطية والزاوية | `gz.msgs.Twist` |
| `/odom` | موقع واتجاه الروبوت (Odometry) | `gz.msgs.Odometry` |
| `/scan` | قراءات الليدار 360° (LiDAR) | `gz.msgs.LaserScan` |
| `/camera/image` | بث الكاميرا الأمامية (RGB) | `gz.msgs.Image` |
| `/imu` | قراءات حساس التسارع والدوران | `gz.msgs.IMU` |

### ب. عناصر نظام الـ BMS
| العنصر | الأسماء داخل الملف | ملاحظات |
| :--- | :--- | :--- |
| **مصابيح الغرف** | `light_Z1`، `light_Z2`، `light_Z3` | `Z1` المكاتب، `Z2` القاعة، `Z3` الممر |
| **إنذارات الأبواب (علوي)** | `alert_Z1`، `alert_Z2`، `alert_Z3` | فوق الأبواب وفي الممر (تبدأ مطفأة) |
| **مؤشرات الأعطال (منخفض)** | `fault_low_Z1`، `fault_low_Z2`، `fault_low_Z3` | على مستوى كاميرا الروبوت للتحقق البصري |
| **الأشخاص (الإشغال)** | `person_Z1`، `person_Z2`، `person_Z2_b`، `person_Z3` | للظهور: `z: 0.10` \| للإخفاء: `z: -5.0` |

---

## 4. اختبار حركة الروبوت والحساسات

### أ. التحكم المباشر من داخل Gazebo (الأسهل)
1. من النقاط الثلاث (**⋮**) أعلى يمين نافذة Gazebo، أضيفي أداة **Teleop**.
2. اكتبي في خانة **Topic**: `/cmd_vel`.
3. حرّكي الروبوت بالأسهم الظاهرة أو عبر لوحة المفاتيح.

### ب. أوامر الحركة من الطرفية (في حال إغلاق Teleop)
```bash
# التقدّم للأمام
gz topic -t "/cmd_vel" -m gz.msgs.Twist -p "linear: {x: 0.4}, angular: {z: 0.0}"

# الدوران لليسار في المكان
gz topic -t "/cmd_vel" -m gz.msgs.Twist -p "linear: {x: 0.0}, angular: {z: 0.7}"

# إيقاف الروبوت
gz topic -t "/cmd_vel" -m gz.msgs.Twist -p "linear: {x: 0.0}, angular: {z: 0.0}"
```

### ج. التأكد من بث الليدار والمشتركين
```bash
# فحص مشترك /cmd_vel
gz topic -i -t /cmd_vel

# قراءة عينة واحدة من الليدار
gz topic -e -t /scan -n 1
```

---

## 5. أوامر اختبار عناصر الـ BMS (من طرفية ثانية)

### أ. التحكم بمصابيح الغرف
```bash
# إطفاء مصباح (مثال: Z1)
gz service -s /world/bms_world/light_config --reqtype gz.msgs.Light --reptype gz.msgs.Boolean --timeout 2000 --req 'name: "light_Z1", is_light_off: true'

# تشغيل مصباح (مثال: Z1)
gz service -s /world/bms_world/light_config --reqtype gz.msgs.Light --reptype gz.msgs.Boolean --timeout 2000 --req 'name: "light_Z1", is_light_off: false, intensity: 1.0'
```

### ب. التحكم بمؤشرات الإنذار (العلوي والمنخفض)
```bash
# تشغيل إنذار عطل في Z1 (العلوي + المنخفض للكاميرا)
gz service -s /world/bms_world/light_config --reqtype gz.msgs.Light --reptype gz.msgs.Boolean --timeout 2000 --req 'name: "alert_Z1", is_light_off: false, intensity: 2.5'
gz service -s /world/bms_world/light_config --reqtype gz.msgs.Light --reptype gz.msgs.Boolean --timeout 2000 --req 'name: "fault_low_Z1", is_light_off: false, intensity: 2.5'

# إطفاء الإنذارات بعد الإصلاح
gz service -s /world/bms_world/light_config --reqtype gz.msgs.Light --reptype gz.msgs.Boolean --timeout 2000 --req 'name: "alert_Z1", is_light_off: true'
gz service -s /world/bms_world/light_config --reqtype gz.msgs.Light --reptype gz.msgs.Boolean --timeout 2000 --req 'name: "fault_low_Z1", is_light_off: true'
```

### ج. إخفاء وإظهار الأشخاص (تمثيل الإشغال)
```bash
# إخفاء شخص Z1 (غرفة فارغة)
gz service -s /world/bms_world/set_pose --reqtype gz.msgs.Pose --reptype gz.msgs.Boolean --timeout 2000 --req 'name: "person_Z1", position: {x: -3.3, y: 1.15, z: -5.0}'

# إعادة إظهاره
gz service -s /world/bms_world/set_pose --reqtype gz.msgs.Pose --reptype gz.msgs.Boolean --timeout 2000 --req 'name: "person_Z1", position: {x: -3.3, y: 1.15, z: 0.10}'
```