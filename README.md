
<div align="center">
  <img src="assets/icon.png" width="64" alt="Smart Layout icon">
  <h1>Maintenance Pro · Smart Layout</h1>
  <p>Automated maintenance map layouts for ArcGIS Pro</p>
  <p><strong>Select · Review · Export</strong></p>
  <p>Version 2.2 | Tested on ArcGIS Pro 3.0 and 3.7</p>
  <p><strong>Developed by Mohammed Al Ismail</strong></p>

  <a href="https://github.com/Mohammad-AAlismail/Maintenance-Pro/raw/main/downloads/MaintenanceSmartLayout37.esriAddinX">
    <img src="https://img.shields.io/badge/Download-ArcGIS%20Pro%203.7-17657D?style=for-the-badge" alt="Download Standard Edition">
  </a>
  <a href="https://github.com/Mohammad-AAlismail/Maintenance-Pro/raw/main/downloads/MaintenanceSmartLayout30%281%29.esriAddinX">
    <img src="https://img.shields.io/badge/Download-ArcGIS%20Pro%203.0%2B-17784B?style=for-the-badge" alt="Download Compatibility Edition">
  </a>
</div>

---

## Download Maintenance Pro V2.2

Choose the edition that matches your ArcGIS Pro version.

| Edition | Target version | Download |
| --- | --- | --- |
| Standard Edition | ArcGIS Pro 3.7 | [Download](https://github.com/Mohammad-AAlismail/Maintenance-Pro/raw/main/downloads/MaintenanceSmartLayout37.esriAddinX) |
| Compatibility Edition | ArcGIS Pro 3.0+ | [Download](https://github.com/Mohammad-AAlismail/Maintenance-Pro/raw/main/downloads/MaintenanceSmartLayout30%281%29.esriAddinX) |

Both editions provide the same core Smart Layout workflow.

Tested on ArcGIS Pro 3.0 and 3.7. Intermediate versions have not been individually verified.

## Overview

Smart Layout is an ArcGIS Pro add-in that turns selected maintenance features into ready-to-export map layouts. Configure your existing maintenance layer and layout once, then select a feature, review its information and export.

### Features

- Read attributes directly from the selected maintenance feature.
- Map existing layer fields to layout text elements with optional and additional fields.
- Center the map on the feature at a configurable scale.
- Optionally isolate the selected maintenance feature during export, without hiding neighboring features permanently.
- Generate a QR code from a configured field or a Google Maps link built from the selected point converted to WGS84.
- Preserve the original layout title, enter a custom title, or read a title from a field.
- Export PDF, PNG, JPG or TIFF at 96, 150, 300 or 600 DPI.
- Automatically suppress selection highlighting during export.
- Restore feature selection after export.
- Use the asset identifier or OBJECTID as the automatic file name, or enter a custom name.
- Save settings and start/stop automatic selection updates.
- Access GitHub and the User Guide directly from the Maintenance Pro ribbon.

## Installation

1. Download the appropriate edition from the download section above.
2. Close ArcGIS Pro.
3. Double-click the downloaded .esriAddinX file.
4. Follow the installation dialog.
5. Open your ArcGIS Pro project.
6. Select the Maintenance Pro ribbon and open Smart Layout.

Visual Studio is not required for installation.

The add-in is not digitally signed. Install only from a trusted source and in accordance with your organization's security policies.

### Compatibility

| ArcGIS Pro | Recommended edition | Status |
| --- | --- | --- |
| 3.7 | Standard Edition | Tested |
| 3.6 | Compatibility Edition | Not individually verified |
| 3.5 | Compatibility Edition | Not individually verified |
| 3.4 | Compatibility Edition | Not individually verified |
| 3.3 | Compatibility Edition | Not individually verified |
| 3.2 | Compatibility Edition | Not individually verified |
| 3.1 | Compatibility Edition | Not individually verified |
| 3.0 | Compatibility Edition | Tested |
| 2.x | None | Not supported |

## Quick start

1. Select the maintenance layer, target layout and map frame.
2. Open **Field & Layout Mapping** and map the fields you need to the existing layout elements. Leave unused mappings empty.
3. Configure the layout title and QR location/source if needed.
4. Configure the scale, automatic selection update and isolation.
5. Choose the export format, DPI and output folder.
6. Click **Save**, then **Start**.
7. Select one feature from the configured maintenance layer and review the displayed data.
8. Choose an automatic or custom file name, then click **Export Layout**.
9. Click **Stop** when finished.

## Interface preview

![Illustrative interface preview using fictional data](assets/interface-preview.png)

*Illustration based on the tool interface; not a screenshot of a live project.*

## Troubleshooting

- **No data:** Confirm that the selected feature belongs to the configured maintenance layer.
- **Missing text:** Check the field and layout-element mappings.
- **Isolation:** Make sure the target map contains the maintenance layer corresponding to your selected feature.
- **QR code:** Confirm that the source and picture element are configured, then scan the exported code to validate it.
- **Export:** Verify that the output folder exists and is writable. Larger layouts and higher DPI can take longer.
- **Compatibility:** Install the edition appropriate for your ArcGIS Pro version.

---

## شرح الأداة بالعربي

تساعد أداة **Maintenance Pro – Smart Layout** على أتمتة إخراج خرائط الصيانة في ArcGIS Pro. بمجرد تحديد نقطة من طبقة الصيانة، تستطيع الأداة قراءة البيانات وتحديث المخطط وإنشاء رمز QR وإعداد الملف للتصدير.

### تحميل الأداة

| الإصدار | رابط التحميل |
| --- | --- |
| ArcGIS Pro 3.7 | [تحميل النسخة الأساسية](https://github.com/Mohammad-AAlismail/Maintenance-Pro/raw/main/downloads/MaintenanceSmartLayout37.esriAddinX) |
| ArcGIS Pro 3.0+ | [تحميل نسخة التوافق](https://github.com/Mohammad-AAlismail/Maintenance-Pro/raw/main/downloads/MaintenanceSmartLayout30%281%29.esriAddinX) |

### مميزات الأداة

- قراءة بيانات العنصر المحدد تلقائيًا.
- تحديث بيانات المخطط وربط الحقول.
- دعم الحقول الإضافية والمخصصة.
- إنشاء رمز QR تلقائيًا.
- تحديد مقياس الرسم وموقع العنصر.
- عزل نقطة الصيانة المطلوبة أثناء التصدير.
- إخفاء لون التحديد أثناء الإخراج واستعادة التحديد بعد الانتهاء.
- التصدير بصيغ PDF وPNG وJPG وTIFF.
- حفظ إعدادات الأداة لكل مشروع.
- تسمية الملفات تلقائيًا أو يدويًا.

### طريقة الاستخدام

1. اختر طبقة الصيانة والمخطط وإطار الخريطة.
2. اربط الحقول بعناصر النص في المخطط حسب احتياجك؛ الحقول الإضافية اختيارية.
3. حدد طريقة كتابة عنوان الخريطة ومصدر رمز QR.
4. اضبط مقياس الرسم والعزل التلقائي.
5. اختر الصيغة والجودة ومجلد الإخراج.
6. احفظ الإعدادات واضغط Start.
7. حدد نقطة واحدة، وراجع البيانات، ثم اضغط Export Layout.
8. اضغط Stop عند الانتهاء.

يمكنك استخدام رقم العنصر لتسمية الملف تلقائيًا أو كتابة اسم مخصص. عند تفعيل العزل، تحقق من ظهور العنصر المطلوب في الإخراج دون نقاط الصيانة الأخرى.

### التوافق

تم اختبار الأداة على ArcGIS Pro 3.0 و3.7. تستهدف نسخة التوافق الإصدارات من 3.0 فما فوق، ولم يتم اختبار جميع الإصدارات الوسيطة بشكل مستقل.

لا يتطلب تثبيت الأداة وجود Visual Studio.

**الخصوصية:** لا تتضمن أمثلة هذا المستودع بيانات تشغيلية أو خرائط مشاريع حقيقية.

---

<div align="center">
  <h3>Developed by Mohammed Al Ismail</h3>
  <p>GIS · Spatial Automation · Smart Layouts</p>
  <p>Maintenance Pro | Version 2.2</p>
  <a href="https://github.com/Mohammad-AAlismail">GitHub Profile</a>
</div>
