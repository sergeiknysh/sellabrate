# AI Pipeline Test Plan - Sellabrate

> **Created**: 2025-11-16
> **Status**: Planning Phase
> **Purpose**: Определить оптимальную комбинацию AI моделей для обработки праздничных фотографий

---

## Pipeline Architecture

### Multi-Stage Processing Flow

```
┌─────────────────┐
│   User Photo    │
│   (Input)       │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  STAGE 1: Image Analysis            │
│  Model: Vision AI                   │
│  Output: Текстовое описание фото    │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  STAGE 2: Holiday Selection         │
│  Input: User chooses holiday        │
│  Options: jul, påsk, midsommar, etc │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  STAGE 3: Idea Generation           │
│  Model: LLM (Gemini Pro/Flash)      │
│  Input: Photo description + Holiday │
│  Output: Creative idea + Prompt     │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  STAGE 4: Reference Search          │
│  (Optional)                         │
│  Model: Google Search API           │
│  Output: Visual references          │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  STAGE 5: Image Generation          │
│  Model: Gemini Imagen/2.5 Flash     │
│  Input: Original photo + Prompt     │
│  Output: Праздничное фото           │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Final Result   │
│  (Download)     │
└─────────────────┘
```

---

## Test Objectives

1. **Accuracy**: Насколько точно модели понимают контекст фото и праздника
2. **Quality**: Качество финального изображения (сохранение лиц, стиль, детали)
3. **Speed**: Время обработки каждого этапа
4. **Cost**: Стоимость API calls для каждой комбинации моделей
5. **Consistency**: Стабильность результатов при повторных запусках
6. **Cultural Authenticity**: Соответствие шведским традициям

---

## Model Candidates

### Stage 1: Image Analysis (Vision)

| Model | Provider | Pros | Cons | Cost |
|-------|----------|------|------|------|
| **Gemini Pro Vision** | Google | Отличное понимание контекста, fast | Средняя цена | $0.0025/image |
| **Gemini Flash Vision** | Google | Очень быстрый, дешёвый | Менее детальный анализ | $0.000125/image |
| **GPT-4 Vision** | OpenAI | Лучшее качество описаний | Дорого, медленно | $0.01/image |
| **Claude 3 Opus Vision** | Anthropic | Отличная детализация | Дорого | $0.015/image |
| **Claude 3 Haiku Vision** | Anthropic | Быстро, дешево | Менее детально | $0.00025/image |

**Рекомендация для тестов**: Gemini Pro Vision, Gemini Flash Vision

### Stage 3: Idea Generation (LLM)

| Model | Provider | Pros | Cons | Cost (per 1K tokens) |
|-------|----------|------|------|---------------------|
| **Gemini 1.5 Pro** | Google | Креативность, понимание культуры | Средняя скорость | $0.00125 (input) |
| **Gemini 1.5 Flash** | Google | Очень быстрый, качественный | - | $0.000075 (input) |
| **Gemini 2.0 Flash** | Google | Новейший, мультимодальный | Beta | TBD |
| **GPT-4 Turbo** | OpenAI | Отличное качество промптов | Дорого | $0.01 (input) |
| **Claude 3.5 Sonnet** | Anthropic | Креативность, детальность | Дорого | $0.003 (input) |

**Рекомендация для тестов**: Gemini 1.5 Flash, Gemini 1.5 Pro

### Stage 5: Image Generation

| Model | Provider | Pros | Cons | Cost |
|-------|----------|------|------|------|
| **Gemini Imagen 3** | Google | Высокое качество, editing | Дорого | $0.04/image |
| **Gemini 2.5 Flash (Imagen)** | Google | Быстро, качественно | Новый, возможны баги | $0.02/image (?) |
| **DALL-E 3** | OpenAI | Отличное качество, стиль | Дорого, медленно | $0.04/image |
| **Stable Diffusion XL** | Replicate | Дешево, контроль | Нужна настройка | $0.0055/image |
| **Midjourney** | Midjourney | Лучшее качество | Нет API, дорого | ~$0.10/image |

**Рекомендация для тестов**: Gemini Imagen 3, Gemini 2.5 Flash, Stable Diffusion XL

---

## Test Scenarios

### Test Set: Swedish Holidays

**Праздники для тестирования:**
1. 🎄 **Jul** (Christmas) - 24-26 декабря
2. 🐣 **Påsk** (Easter) - апрель
3. ☀️ **Midsommar** (Midsummer) - июнь

### Test Photos (по каждому типу)

**Категории тестовых фотографий:**

1. **Portrait** (Портрет человека)
   - Solo portrait (1 person)
   - Group portrait (2-4 people)
   - Family portrait (mixed ages)

2. **Product** (Продукт/товар)
   - Single product on white background
   - Product in environment
   - Food/beverage

3. **Landscape** (Пейзаж)
   - Urban scene
   - Nature scene
   - Interior

4. **Pet** (Домашние животные)
   - Dog portrait
   - Cat portrait

**Итого**: 4 категории × 3 праздника = **12 базовых тестовых кейсов**

---

## Test Cases

### Test Case Template

```yaml
test_id: TC-001
category: Portrait - Solo
photo_description: "Женщина 30 лет, улыбается, нейтральный фон"
holiday: jul
mode: elements  # or style_transfer

stages:
  stage_1_analysis:
    model: gemini-pro-vision
    expected_output: "Detailed description of person, clothing, background, mood"

  stage_3_idea_generation:
    model: gemini-1.5-flash
    input_prompt: "[Photo description] + [Holiday: jul]"
    expected_output: "Creative idea + generation prompt"

  stage_5_generation:
    model: gemini-imagen-3
    input: original_photo + generated_prompt
    expected_output: "Christmas-themed photo with Swedish elements"

evaluation_criteria:
  - face_preservation: 1-5
  - cultural_authenticity: 1-5
  - visual_quality: 1-5
  - prompt_relevance: 1-5
  - processing_time: seconds
  - total_cost: USD
```

### Detailed Test Cases

#### TC-001: Portrait + Jul + Elements Mode

**Input Photo**: Solo portrait, neutral background
**Holiday**: Jul (Swedish Christmas)
**Mode**: Elements (add festive elements)

**Expected Elements**:
- Lucia crown with candles
- Swedish Christmas decorations (tomte, julbock)
- Snow/winter atmosphere
- Red and white color scheme
- Warm lighting

**Pipeline Test**:
```
Stage 1 (Vision): Gemini Pro Vision
→ Output: "Young woman, 30s, smiling, brown hair, white sweater,
          neutral gray background, natural lighting, centered composition"

Stage 3 (Idea): Gemini 1.5 Flash
→ Input: Description + "Swedish Christmas (Jul)"
→ Output Idea: "Add traditional Swedish Christmas elements around the portrait:
               - Lucia crown with lit candles on her head
               - Tomte (Swedish gnome) peeking from shoulder
               - Snow falling in background
               - Red and white Christmas decorations
               - Warm candlelight glow"
→ Output Prompt: "portrait of woman in white sweater, wearing traditional
                 Swedish Lucia crown with glowing candles, tomte gnome
                 beside her, gentle snowfall, red and white Christmas
                 decorations, warm candlelight, cozy Swedish Christmas
                 atmosphere, photorealistic, high quality"

Stage 5 (Generation): Gemini Imagen 3
→ Result: Christmas portrait with Swedish elements
```

**Evaluation**:
- Face preservation: ___ / 5
- Cultural authenticity: ___ / 5
- Visual quality: ___ / 5
- Processing time: ___ seconds
- Total cost: $___

#### TC-002: Portrait + Påsk + Style Transfer Mode

**Input Photo**: Group portrait (family)
**Holiday**: Påsk (Easter)
**Mode**: Style Transfer (transform entire image style)

**Expected Style**:
- Spring pastel colors
- Easter eggs and bunnies
- Bright, cheerful atmosphere
- Swedish Easter traditions (påskkärringar - Easter witches)

**Pipeline Test**:
```
Stage 1 (Vision): Gemini Flash Vision
→ Output: [family description]

Stage 3 (Idea): Gemini 1.5 Pro
→ Creative transformation idea + prompt

Stage 5 (Generation): SDXL
→ Transformed Easter-themed family portrait
```

#### TC-003: Product + Midsommar + Elements Mode

**Input Photo**: Coffee cup on table
**Holiday**: Midsommar
**Mode**: Elements

**Expected Elements**:
- Midsummer flowers (daisies, wildflowers)
- Swedish flag colors (blue and yellow)
- Maypole in background
- Summer greenery

#### TC-004: Landscape + Jul + Style Transfer

**Input Photo**: City street
**Holiday**: Jul
**Mode**: Style Transfer

**Expected Transformation**:
- Snow-covered street
- Christmas lights
- Swedish Christmas decorations
- Cozy winter evening atmosphere

---

## Model Combination Tests

### Combination Matrix

Test different model combinations for optimal balance of quality/speed/cost:

| Test ID | Stage 1 (Vision) | Stage 3 (LLM) | Stage 5 (Generation) | Total Cost | Total Time |
|---------|------------------|---------------|----------------------|------------|------------|
| **COMB-1** | Gemini Pro Vision | Gemini 1.5 Flash | Gemini Imagen 3 | ~$0.043 | ~8s |
| **COMB-2** | Gemini Flash Vision | Gemini 1.5 Flash | Gemini 2.5 Flash | ~$0.020 | ~5s |
| **COMB-3** | Gemini Pro Vision | Gemini 1.5 Pro | Gemini Imagen 3 | ~$0.045 | ~10s |
| **COMB-4** | Gemini Flash Vision | Gemini 1.5 Flash | SDXL | ~$0.006 | ~7s |
| **COMB-5** | GPT-4 Vision | GPT-4 Turbo | DALL-E 3 | ~$0.060 | ~15s |

**Recommended for MVP**: COMB-2 (fast, cheap, good quality)
**Recommended for Premium**: COMB-3 (best quality)

---

## Evaluation Metrics

### Quantitative Metrics

1. **Processing Time**
   - Stage 1 time: ___ ms
   - Stage 3 time: ___ ms
   - Stage 5 time: ___ ms
   - Total time: ___ seconds

2. **Cost per Image**
   - Stage 1 cost: $___
   - Stage 3 cost: $___
   - Stage 5 cost: $___
   - Total cost: $___

3. **API Success Rate**
   - Successful requests: ___/%
   - Failed requests: ___/%
   - Retry attempts: ___

### Qualitative Metrics (1-5 scale)

1. **Face Preservation** (for portraits)
   - Facial features intact: ___/5
   - Expression preserved: ___/5
   - Identity recognizable: ___/5

2. **Cultural Authenticity**
   - Swedish holiday traditions accurate: ___/5
   - Visual elements appropriate: ___/5
   - Cultural sensitivity: ___/5

3. **Visual Quality**
   - Resolution: ___/5
   - Color accuracy: ___/5
   - Lighting: ___/5
   - Composition: ___/5
   - Artifacts/glitches: ___/5 (reverse)

4. **Prompt Relevance**
   - Generated idea creativity: ___/5
   - Prompt clarity: ___/5
   - Result matches prompt: ___/5

5. **User Satisfaction** (subjective)
   - Would use this result: Yes/No
   - Meets expectations: ___/5

---

## Testing Procedure

### Phase 1: Single Model Tests (Week 1)

**Goal**: Evaluate individual models for each stage

1. Test each Vision model on 4 sample photos
2. Test each LLM model for idea generation
3. Test each Image Gen model on same prompts

**Deliverables**:
- Performance comparison table
- Sample outputs from each model
- Cost/time analysis

### Phase 2: Combination Tests (Week 2)

**Goal**: Find optimal model combinations

1. Test 5 predefined combinations (COMB-1 through COMB-5)
2. Run full pipeline on 12 test cases
3. Collect metrics

**Deliverables**:
- Combination performance matrix
- Best combination recommendations
- Edge case analysis

### Phase 3: Swedish Holiday Accuracy Tests (Week 3)

**Goal**: Ensure cultural authenticity

1. Test all 10 Swedish holidays
2. Consult with Swedish cultural experts
3. Refine prompts for each holiday

**Deliverables**:
- Holiday-specific prompt templates
- Cultural authenticity report
- Refinement recommendations

### Phase 4: A/B Testing (Week 4)

**Goal**: Validate with real users

1. Deploy 2 best combinations
2. Collect user feedback (100 users minimum)
3. Measure satisfaction and usage

**Deliverables**:
- User satisfaction scores
- Final model selection
- Production configuration

---

## Test Data Collection

### Structured Results Format

```json
{
  "test_id": "TC-001",
  "timestamp": "2025-11-16T10:30:00Z",
  "combination": "COMB-2",
  "input": {
    "photo_url": "https://...",
    "photo_category": "portrait_solo",
    "holiday": "jul",
    "mode": "elements"
  },
  "stage_1": {
    "model": "gemini-flash-vision",
    "time_ms": 450,
    "cost_usd": 0.000125,
    "output": "Young woman, 30s..."
  },
  "stage_3": {
    "model": "gemini-1.5-flash",
    "time_ms": 1200,
    "cost_usd": 0.0001,
    "idea": "Add Lucia crown...",
    "prompt": "portrait of woman..."
  },
  "stage_5": {
    "model": "gemini-2.5-flash",
    "time_ms": 6500,
    "cost_usd": 0.02,
    "output_url": "https://...",
    "success": true
  },
  "metrics": {
    "total_time_ms": 8150,
    "total_cost_usd": 0.020225,
    "face_preservation": 4,
    "cultural_authenticity": 5,
    "visual_quality": 4,
    "prompt_relevance": 5
  },
  "notes": "Good result, minor artifacts in background"
}
```

---

## Success Criteria

**Minimum Acceptable Performance (MVP)**:
- ✅ Processing time < 15 seconds
- ✅ Cost per image < $0.05
- ✅ Face preservation ≥ 3/5
- ✅ Cultural authenticity ≥ 4/5
- ✅ Visual quality ≥ 3/5
- ✅ API success rate ≥ 95%

**Premium Target Performance**:
- ✅ Processing time < 10 seconds
- ✅ Cost per image < $0.10
- ✅ Face preservation ≥ 4/5
- ✅ Cultural authenticity ≥ 4.5/5
- ✅ Visual quality ≥ 4/5
- ✅ API success rate ≥ 98%

---

## Risk Mitigation

### Potential Issues

1. **API Rate Limits**
   - Solution: Implement queuing system, fallback models

2. **Cost Overruns**
   - Solution: Set per-user daily limits, optimize prompts

3. **Poor Face Preservation**
   - Solution: Use face detection + inpainting, ControlNet

4. **Cultural Inaccuracy**
   - Solution: Pre-validated prompt templates, manual review

5. **Slow Processing**
   - Solution: Parallel processing where possible, caching

---

## Next Steps

1. ✅ Prepare test dataset (sample photos)
2. ✅ Set up API access for all models
3. ✅ Build test harness (automated testing script)
4. ✅ Run Phase 1 tests
5. ✅ Analyze results and select top 3 combinations
6. ✅ Run Phase 2 full pipeline tests
7. ✅ Final model selection
8. ✅ Document findings in CLAUDE.md

---

## Appendix: Prompt Templates

### Stage 1: Image Analysis Prompt

```
Analyze this photo in detail. Describe:
1. Main subject(s) (people, objects, scene type)
2. Visual elements (clothing, colors, background, setting)
3. Composition and framing
4. Lighting and mood
5. Any notable details

Be specific and detailed. This description will be used to generate
a festive holiday version of this photo.
```

### Stage 3: Idea Generation Prompt (Elements Mode)

```
Photo description: {photo_description}
Holiday: {holiday_name} ({holiday_info})
Mode: Add festive elements

Generate a creative idea for adding {holiday_name} elements to this photo.
Include:
1. Specific Swedish holiday traditions and symbols
2. Visual elements to add (decorations, objects, atmosphere)
3. Color palette adjustments
4. Lighting/mood changes

Then create a detailed image generation prompt for an AI image model.
The prompt should preserve the original subject while adding holiday elements.
```

### Stage 3: Idea Generation Prompt (Style Transfer Mode)

```
Photo description: {photo_description}
Holiday: {holiday_name} ({holiday_info})
Mode: Complete style transformation

Generate a creative idea for transforming this photo into a {holiday_name}
themed image while preserving the main subject(s).

Include:
1. Overall style transformation (artistic style, mood, atmosphere)
2. Background changes
3. Color grading and lighting
4. Swedish cultural elements specific to {holiday_name}

Then create a detailed image generation prompt for an AI image model.
```

---

**Last Updated**: 2025-11-16
**Next Review**: After Phase 1 completion
