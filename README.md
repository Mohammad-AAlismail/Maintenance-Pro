<div align="center">
  <img src="assets/icon.png" width="64" alt="Smart Layout icon">
  <h1>Maintenance Pro · Smart Layout</h1>
  <p>Automated maintenance map layouts for ArcGIS Pro</p>
  <p><strong>Select · Review · Export</strong></p>
  <p>Version 2.2 | Tested on ArcGIS Pro 3.7</p>
  <p><strong>Developed by Mohammed Al Ismail</strong></p>
</div>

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
- Use the asset identifier (or OBJECTID if unmapped) as the automatic file name, or enter a custom name.
- Save settings and start/stop automatic selection updates.

## Installation

**[Download the installation package (.esriAddinX)](downloads/MaintenanceSmartLayout37.esriAddinX)**

Version 2.2 includes developer attribution and GitHub and User Guide buttons in the Maintenance Pro ribbon. The installer requires ArcGIS Pro 3.7 or a compatible later version; older versions have not been verified.

To install:
1. Close ArcGIS Pro.
2. Double-click the .esriAddInX file and follow the installation dialog.
3. Open your ArcGIS Pro project.
4. Select **Maintenance Pro → Smart Layout**.

### Compatibility

| ArcGIS Pro | Status |
| --- | --- |
| 3.7 | Tested by the developer |
| 3.5–3.6 | Not yet verified |
| 3.0–3.4 | Not yet verified |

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

---

## شرح الأداة بالعربي

تساعد أداة **Maintenance Pro – Smart Layout** على أتمتة إخراج خرائط الصيانة في ArcGIS Pro. بمجرد تحديد نقطة من طبقة الصيانة، تستطيع الأداة قراءة البيانات وتحديث المخطط وإنشاء رمز QR وإعداد الملف للتصدير.

### طريقة الاستخدام

1. اختر طبقة الصيانة والمخطط وإطار الخريطة.
2. اربط الحقول بعناصر النص في المخطط حسب احتياجك؛ الحقول الإضافية اختيارية.
3. حدد طريقة كتابة عنوان الخريطة ومصدر رمز QR.
4. اضبط مقياس الرسم والعزل التلقائي.
5. اختر الصيغة والجودة ومجلد الإخراج.
6. احفظ الإعدادات واضغط Start.
7. حدد نقطة واحدة، وراجع البيانات، ثم اضغط Export Layout.

يمكنك استخدام رقم العنصر لتسمية الملف تلقائيًا أو كتابة اسم مخصص. عند تفعيل العزل، تحقق من ظهور العنصر المطلوب في الإخراج دون نقاط الصيانة الأخرى.

**تطوير: Mohammed Al Ismail**

**التوافق:** تم اختبار الأداة على ArcGIS Pro 3.7. الإصدارات الأقدم تحتاج إلى اختبار مستقل قبل اعتمادها.

**الخصوصية:** لا تتضمن أمثلة هذا المستودع بيانات تشغيلية أو خرائط مشاريع حقيقية.
