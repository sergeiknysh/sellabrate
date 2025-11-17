# Test Setup Guide - Sellabrate AI Pipeline Testing

> **Created**: 2025-11-16
> **Purpose**: Инструкция по настройке и запуску тестов AI pipeline с реальными B2B референсами

---

## Quick Start

### Prerequisites

1. **API Keys** (получить перед тестированием):
   ```bash
   # Google AI Studio (Gemini)
   GOOGLE_AI_API_KEY=your_key_here

   # Optional: Alternative providers
   OPENAI_API_KEY=your_key_here
   REPLICATE_API_TOKEN=your_token_here
   ```

2. **Test Images** (разместить в соответствующих папках):
   - Рыбная фабрика: `/docs/testing/test-assets/fish-factory/`
   - Производитель кухонь: `/docs/testing/test-assets/furniture/`

---

## Test Assets Organization

### Directory Structure

```
docs/testing/
├── TEST_SETUP_GUIDE.md          # This file
├── TEST_RESULTS_TEMPLATE.md     # Template for recording results
├── test-assets/                 # Test images from real clients
│   ├── fish-factory/            # Рыбная фабрика
│   │   ├── salmon-01.jpg        # Fresh salmon fillet
│   │   ├── salmon-02.jpg        # Whole salmon
│   │   ├── caviar-01.jpg        # Red caviar in jar
│   │   ├── caviar-02.jpg        # Caviar on plate
│   │   ├── seafood-01.jpg       # Mixed seafood
│   │   └── README.md            # Client context & requirements
│   │
│   └── furniture/               # Производитель кухонь
│       ├── kitchen-01.jpg       # Modern white kitchen
│       ├── kitchen-02.jpg       # Traditional kitchen
│       ├── table-01.jpg         # Dining table
│       ├── table-02.jpg         # Kitchen island
│       ├── cabinets-01.jpg      # Kitchen cabinets
│       └── README.md            # Client context & requirements
│
└── test-results/                # Test results (JSON + images)
    ├── 2025-11-16_test-run-1/
    │   ├── results.json
    │   ├── TC-001_salmon_jul_elements.jpg
    │   ├── TC-002_caviar_pask_elements.jpg
    │   └── ...
    └── ...
```

---

## Test Assets Preparation

### Fish Factory (Рыбная фабрика)

**Client Context**:
- Company: [Client name]
- Products: Fresh fish, caviar, seafood
- Target holidays: Jul, Påsk, Midsommar
- Use case: Marketing materials for website and social media
- Quality requirements: Professional food photography

**Image Requirements**:
- Format: JPG, PNG, or WEBP
- Resolution: 1920x1080px minimum (recommended)
- Background: Preferably neutral or white for easier processing
- Lighting: Good quality, evenly lit
- Focus: Sharp, clear product details

**Place your images in**:
```
docs/testing/test-assets/fish-factory/
```

**Naming convention**:
```
[product]-[number].jpg
Examples:
- salmon-01.jpg
- salmon-02.jpg
- caviar-red-01.jpg
- seafood-mixed-01.jpg
```

### Furniture Manufacturer (Производитель кухонь)

**Client Context**:
- Company: [Client name]
- Products: Kitchen furniture, dining tables, cabinets
- Target holidays: Jul, Midsommar, Påsk
- Use case: Seasonal catalog images and e-commerce
- Quality requirements: Interior design magazine quality

**Image Requirements**:
- Format: JPG, PNG, or WEBP
- Resolution: 2048x1536px minimum (recommended)
- Scene: Complete kitchen or furniture piece in context
- Lighting: Natural or professional
- Style: Scandinavian design aesthetic

**Place your images in**:
```
docs/testing/test-assets/furniture/
```

**Naming convention**:
```
[product]-[style]-[number].jpg
Examples:
- kitchen-modern-01.jpg
- kitchen-traditional-01.jpg
- table-dining-01.jpg
- cabinets-white-01.jpg
```

---

## Test Execution Plan

### Phase 1: Single Model Tests (Week 1)

**Goal**: Identify best performing models for each stage

**Test Cases**: 6 images (3 fish + 3 furniture)

1. **Vision Models Test**
   - Test Gemini Pro Vision vs Gemini Flash Vision
   - Evaluate: Accuracy of description, processing time, cost

2. **LLM Models Test**
   - Test Gemini 1.5 Flash vs Gemini 1.5 Pro
   - Evaluate: Idea creativity, prompt quality, cultural accuracy

3. **Image Generation Test**
   - Test Gemini Imagen 3 vs Gemini 2.5 Flash
   - Evaluate: Visual quality, product preservation, authenticity

**Deliverable**: Model performance comparison table

### Phase 2: Full Pipeline Tests (Week 2)

**Goal**: Test complete pipeline with different model combinations

**Test Cases**: 12 images total

**Combinations to test**:
- COMB-1: Gemini Pro + Flash + Imagen 3
- COMB-2: Gemini Flash + Flash + 2.5 Flash ⭐ (recommended for MVP)
- COMB-3: Gemini Pro + Pro + Imagen 3 💎 (premium quality)

**Test Matrix**:

| Test ID | Product | Holiday | Mode | Combination | Priority |
|---------|---------|---------|------|-------------|----------|
| TC-001 | Salmon | Jul | Elements | COMB-2 | HIGH |
| TC-002 | Caviar | Påsk | Elements | COMB-2 | HIGH |
| TC-003 | Kitchen | Midsommar | Style Transfer | COMB-3 | HIGH |
| TC-004 | Table | Jul | Elements | COMB-2 | MEDIUM |
| TC-005 | Salmon | Midsommar | Elements | COMB-1 | MEDIUM |
| TC-006 | Kitchen | Jul | Elements | COMB-2 | MEDIUM |

**Deliverable**: Full pipeline results with images and metrics

### Phase 3: Client Validation (Week 3)

**Goal**: Get feedback from actual B2B clients

**Process**:
1. Select 3-5 best results from Phase 2
2. Present to clients (fish factory + furniture manufacturer)
3. Collect feedback:
   - Would you use this for marketing? (Yes/No)
   - Quality rating (1-5)
   - What needs improvement?
   - Cultural authenticity rating (1-5)

**Deliverable**: Client feedback summary + adjustments needed

---

## Running Tests

### Manual Testing (Initial)

**Step 1: Prepare Test Image**
```bash
# Place image in test-assets folder
cp /path/to/your/salmon.jpg docs/testing/test-assets/fish-factory/salmon-01.jpg
```

**Step 2: Run Through Pipeline**

**Stage 1: Image Analysis** (Gemini Vision API)
```python
# Example API call
from google import generativeai as genai

genai.configure(api_key=GOOGLE_AI_API_KEY)
model = genai.GenerativeModel('gemini-pro-vision')

with open('salmon-01.jpg', 'rb') as f:
    image_data = f.read()

prompt = """Analyze this photo in detail. Describe:
1. Main subject (product type, appearance)
2. Visual elements (colors, textures, presentation)
3. Background and setting
4. Lighting and mood
5. Notable details

Be specific and detailed for food/product photography."""

response = model.generate_content([prompt, image_data])
description = response.text

# Record: Time, Cost, Output quality
```

**Stage 3: Idea Generation** (Gemini LLM)
```python
model = genai.GenerativeModel('gemini-1.5-flash')

prompt = f"""Photo description: {description}
Holiday: Swedish Christmas (Jul)
Mode: Add festive elements

Generate a creative idea for adding Jul elements to this product photo.
Include:
1. Specific Swedish Christmas traditions and symbols
2. Visual elements to add
3. Color palette adjustments
4. Lighting/mood changes

Then create a detailed image generation prompt."""

response = model.generate_content(prompt)
idea_and_prompt = response.text

# Record: Time, Cost, Creativity rating
```

**Stage 5: Image Generation** (Gemini Imagen)
```python
# Use generated prompt from Stage 3
# Call Gemini Imagen API with original image + prompt
# Record: Time, Cost, Visual quality
```

**Step 3: Evaluate Result**

Use metrics from `/docs/AI_PIPELINE_TEST_PLAN.md`:
- Product preservation: ___/5
- Cultural authenticity: ___/5
- Visual quality: ___/5
- Marketing suitability: ___/5

**Step 4: Record Results**

Use template from `TEST_RESULTS_TEMPLATE.md`

---

## Automated Testing (Future)

**Test Script** (to be created):
```bash
# Run single test
npm run test:pipeline -- --image salmon-01.jpg --holiday jul --mode elements --combination COMB-2

# Run batch tests
npm run test:pipeline:batch -- --config test-config.json

# Generate report
npm run test:report -- --run-id 2025-11-16_test-run-1
```

---

## Success Criteria Checklist

Before proceeding to next phase, ensure:

### Phase 1 ✓
- [ ] All 3 vision models tested on 2+ images each
- [ ] All 2 LLM models tested with same descriptions
- [ ] All 2 image generation models tested with same prompts
- [ ] Performance data collected (time, cost, quality)
- [ ] Best model for each stage identified

### Phase 2 ✓
- [ ] 12+ full pipeline tests completed
- [ ] 3+ model combinations tested
- [ ] Metrics recorded for all tests
- [ ] Visual results saved
- [ ] Cost analysis completed
- [ ] Recommended combination selected

### Phase 3 ✓
- [ ] 3-5 results presented to clients
- [ ] Client feedback collected
- [ ] Satisfaction scores recorded (≥4/5 target)
- [ ] Improvement areas identified
- [ ] Final adjustments made

---

## Cost Tracking

**Budget Allocation** (suggested):
- Phase 1: $20-30 (model evaluation)
- Phase 2: $50-100 (full pipeline tests)
- Phase 3: $30-50 (client validation)
- **Total**: ~$100-180 for complete testing

**Cost Monitoring**:
Track in spreadsheet or JSON:
```json
{
  "test_id": "TC-001",
  "costs": {
    "stage_1_vision": 0.0025,
    "stage_3_llm": 0.0001,
    "stage_5_generation": 0.02,
    "total": 0.0226
  }
}
```

---

## Tips for Best Results

### For Food Photography (Fish Factory)

1. **Product Visibility**: Ensure prompt emphasizes product preservation
   - "keep the salmon clearly visible and recognizable"
   - "maintain product as main focus"

2. **Appetizing Appearance**: Food-specific prompts
   - "professional food photography"
   - "appetizing, high-end restaurant quality"
   - "fresh, vibrant colors"

3. **Cultural Elements**: Swedish food traditions
   - Lingonberries (traditional accompaniment)
   - Dill (Swedish herb)
   - Traditional table settings

### For Furniture (Kitchen Manufacturer)

1. **Product Integrity**: Preserve furniture details
   - "maintain cabinet details and design"
   - "preserve furniture proportions"

2. **Interior Design**: Magazine-quality aesthetics
   - "Scandinavian interior design"
   - "cozy, aspirational home"
   - "natural lighting"

3. **Holiday Context**: Subtle, tasteful decorations
   - Not overwhelming the furniture
   - Complementing the design
   - Realistic and livable

---

## Common Issues & Solutions

### Issue 1: Product becomes distorted
**Solution**: Adjust prompt to emphasize product preservation:
```
"IMPORTANT: Preserve the exact appearance and details of [product].
Only add decorative elements around it, do not modify the product itself."
```

### Issue 2: Unrealistic/stereotypical Swedish elements
**Solution**: Use specific, authentic references:
```
Instead of: "Swedish Christmas"
Use: "Traditional Swedish jul celebration with tomte (Swedish gnome),
real spruce branches, and red-white color scheme"
```

### Issue 3: Poor lighting in generated image
**Solution**: Be specific about lighting in prompt:
```
"warm, golden candlelight"
"bright summer daylight from large windows"
"soft, natural lighting, overcast day"
```

### Issue 4: Image looks AI-generated (artifacts)
**Solution**:
- Try higher quality model (Imagen 3 vs 2.5 Flash)
- Adjust guidance scale
- Request "photorealistic, professional photography"

---

## Next Steps After Testing

Once testing is complete:

1. **Document Findings**
   - Update `/docs/AI_PIPELINE_TEST_PLAN.md` with results
   - Add "Lessons Learned" section to CLAUDE.md

2. **Finalize Model Selection**
   - Select MVP combination (free tier)
   - Select Premium combination (paid tier)
   - Document in tech stack

3. **Create Prompt Library**
   - Save best-performing prompts
   - Organize by holiday + product category
   - Store in `/packages/shared/constants/prompts/`

4. **Build Production Pipeline**
   - Implement selected models
   - Add error handling and retries
   - Set up monitoring

5. **Prepare for Launch**
   - Set up API rate limits
   - Configure watermarking for free tier
   - Create pricing structure

---

## Contact & Support

If you encounter issues during testing:

1. Check `/docs/AI_PIPELINE_TEST_PLAN.md` for detailed test procedures
2. Review Common Issues section above
3. Document unexpected behavior for future reference

---

**Last Updated**: 2025-11-16
**Status**: Ready for Phase 1 testing
**Next Review**: After Phase 1 completion
