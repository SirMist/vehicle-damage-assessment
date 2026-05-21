[Vehicle Damage Assessment](https://apify.com/ntriqpro/vehicle-damage-assessment?fpr=data)

# Vehicle Damage Assessment

Analyze vehicle damage photos with AI-powered vision analysis. Detect dents, scratches, cracks, and estimate repair complexity — perfect for insurance claims and auto body shop assessments.

## Features

- **Multi-part analysis**: Identify damage location, type, and severity
- **Repair complexity estimation**: Low, medium, or high complexity assessment
- **Safety concerns detection**: Identify structural, airbag, and glass hazards
- **Confidence scoring**: AI confidence level (0.0 to 1.0) for each analysis
- **Batch processing**: Analyze up to 20 vehicle photos in one run
- **Local AI processing**: Qwen2.5-VL vision model via ntriq AI infrastructure

## Input

Provide either a single image URL or array of URLs:

```
{
  "imageUrl": "https://example.com/vehicle-damage.jpg"
}
```

Or for batch processing:

```
{
  "imageUrls": [
    "https://example.com/vehicle-1.jpg",
    "https://example.com/vehicle-2.jpg"
  ],
  "maxImages": 20
}
```

## Output

Each analysis produces a structured damage assessment:

```
{
  "imageUrl": "https://example.com/vehicle-damage.jpg",
  "status": "success",
  "damageDetected": true,
  "overallSeverity": "moderate",
  "damages": [
    {
      "area": "front_bumper",
      "damageType": "dent",
      "severity": "moderate",
      "description": "Significant dent in center of front bumper"
    },
    {
      "area": "hood",
      "damageType": "scratch",
      "severity": "minor",
      "description": "Surface scratch on hood, paint exposed"
    }
  ],
  "estimatedRepairComplexity": "medium",
  "safetyConcerns": false,
  "safetyNotes": "",
  "confidence": 0.87,
  "model": "Qwen2.5-VL",
  "processingTimeMs": 2341
}
```

### Output Fields

| Field | Type | Description |
| --- | --- | --- |
| `imageUrl` | string | Original image URL |
| `status` | string | "success" or "error" |
| `damageDetected` | boolean | Whether damage was found |
| `overallSeverity` | string | "none", "minor", "moderate", "severe", or "total_loss" |
| `damages` | array | Array of damage objects with area, damageType, severity, description |
| `estimatedRepairComplexity` | string | "low", "medium", or "high" |
| `safetyConcerns` | boolean | Safety hazards identified |
| `safetyNotes` | string | Details of safety issues (structural, airbag, glass, steering) |
| `confidence` | number | AI confidence 0.0-1.0 |
| `model` | string | Vision model identifier |
| `processingTimeMs` | number | Processing time in milliseconds |

## Pricing

**$0.20 per analysis** (charged on success only)

## Supported Damage Types

- `dent` — Impact deformation
- `scratch` — Surface abrasion
- `crack` — Fracture in material
- `shatter` — Broken glass
- `deformation` — Bent or warped
- `paint_damage` — Paint loss or chipping
- `rust` — Corrosion

## Supported Vehicle Parts

Common areas analyzed include:

- Front/rear bumpers
- Hood
- Windshield/windows
- Doors (front/rear, left/right)
- Fenders (front/rear)
- Quarter panels
- Side mirrors
- Taillights/headlights
- Trunk/tailgate
- Roof

## Legal Notice

### NOT a Professional or Insurance Assessment (IMPORTANT)

- This tool provides AI-assisted PRELIMINARY damage analysis for INFORMATIONAL PURPOSES ONLY.
- Results are NOT a substitute for professional vehicle inspection or certified damage appraisal.
- DO NOT use this tool's output for insurance claims, legal proceedings, or official valuations.
- Insurance claims require assessment by a licensed insurance adjuster in your jurisdiction.
- Using AI-generated damage estimates in insurance claims may result in claim denial or fraud allegations.

### Before You Upload

- REMOVE or BLUR license plates, VIN numbers, and any personally identifiable information from photos before uploading.
- Vehicle registration numbers and VINs are considered personal data under GDPR and CCPA.
- We do not extract, store, or process license plate or VIN information, but you should redact them as a precaution.

### Accuracy Limitations

- AI analysis accuracy varies significantly by image quality, angle, lighting, and damage type.
- The model cannot detect hidden, internal, or structural damage not visible in photos.
- Severity estimates and repair complexity ratings are rough approximations only.
- Always consult a certified mechanic or body shop for actual repair assessments.

### Liability

- The developer assumes NO liability for any decisions made based on this tool's output.
- This includes but is not limited to: insurance claims, repair decisions, vehicle purchases, safety determinations, and legal proceedings.
- Users are solely responsible for verifying results with qualified automotive professionals.

### Data Processing

- Vehicle images are processed on our local AI server and immediately discarded after analysis.
- No images are stored, cached, or shared with third parties.
- We do not retain any vehicle identification information.

## Use Cases

✅ **Recommended:**

- Initial damage assessment for insurance claims
- Quick reference for auto body shops
- Vehicle condition documentation
- Fleet management damage tracking
- Quick quotes before professional inspection

❌ **Not Recommended:**

- Official insurance appraisals (use certified adjusters)
- Safety certifications or compliance (use inspectors)
- Legal/liability determinations (use professionals)
- Single image reliance (multiple angles recommended)

## Example Workflow

1. Photograph vehicle damage from multiple angles
2. Provide URLs to clear, well-lit images
3. Receive AI assessment with confidence scores
4. **Verify results with a professional inspector**
5. Use for preliminary documentation or quick estimates

## Support

For questions or issues, contact: [support@ntriq.co.kr](mailto:support@ntriq.co.kr)

---

**Remember:** This is AI-assisted analysis for informational purposes. Always consult qualified professionals for important decisions.

---

## 🔗 Related Actors by ntriqpro

Extend this actor with the ntriqpro intelligence network:

- [**video-intelligence-analyzer**](https://apify.com/ntriqpro/video-intelligence-analyzer) — Video/image AI analyzer (transcripts, scenes, objects)
- [**table-chart-extractor**](https://apify.com/ntriqpro/table-chart-extractor) — Table and chart data extraction
- [**image-batch-optimizer**](https://apify.com/ntriqpro/image-batch-optimizer) — Bulk image optimization (resize/compress)

## ⭐ Love it? Leave a Review

Your rating helps professionals discover this actor. [Rate it here](https://apify.com/ntriqpro/vehicle-damage-assessment/reviews).