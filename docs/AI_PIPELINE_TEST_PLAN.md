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

**Фокус: B2B продукты без людей в кадре**

**Категории тестовых фотографий:**

1. **Food Products** (Продукты питания)
   - Рыба (целая, филе, на блюде)
   - Икра (в банке, на блюде, на бутерброде)
   - Морепродукты (креветки, мидии)
   - Готовые блюда

2. **Furniture & Interior** (Мебель и интерьер)
   - Кухонная мебель (шкафы, столешницы, острова)
   - Обеденные столы и стулья
   - Кухонные аксессуары
   - Интерьерные сцены (кухня в сборе)

3. **Beverages** (Напитки)
   - Вино, пиво (бутылки и бокалы)
   - Соки, напитки
   - Кофе, чай
   - Праздничные напитки (глёг, пунш)

4. **Packaged Goods** (Упакованные товары)
   - Продукты в упаковке (рыба в вакууме)
   - Подарочные наборы
   - Праздничные корзины
   - Товары в брендированной упаковке

**B2B Use Cases:**
- 🐟 **Рыбная фабрика**: Рыба + икра для рождественского стола (jul)
- 🪑 **Производитель мебели**: Кухонная мебель в праздничном интерьере
- 🍺 **Пивоварня**: Пиво для Midsommar celebration
- 🎁 **Ритейлер**: Подарочные наборы для разных праздников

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

#### TC-001: Fish Product + Jul + Elements Mode

**Input Photo**: Fresh salmon fillet on white plate
**Holiday**: Jul (Swedish Christmas)
**Mode**: Elements (add festive elements)
**B2B Client**: Рыбная фабрика

**Expected Elements**:
- Swedish Christmas table setting (red tablecloth, candles)
- Traditional garnishes (dill, lemon, cranberries)
- Lucia candles in background
- Snow/winter atmosphere outside window
- Warm, cozy lighting
- Festive decorations (tomte, julbock)

**Pipeline Test**:
```
Stage 1 (Vision): Gemini Pro Vision
→ Output: "Fresh salmon fillet, pink-orange color, placed on white ceramic plate,
          minimal garnish, neutral white background, professional food photography,
          soft overhead lighting, centered composition"

Stage 3 (Idea): Gemini 1.5 Flash
→ Input: Description + "Swedish Christmas (Jul)"
→ Output Idea: "Transform into Swedish Christmas feast presentation:
               - Place on traditional red Christmas tablecloth
               - Add Swedish Christmas garnishes (dill, lingonberries)
               - Add lit candles around the plate
               - Include Swedish Christmas decorations (tomte figure, spruce branches)
               - Create warm, festive evening lighting
               - Add snowy window view in background"
→ Output Prompt: "professional food photography of fresh salmon fillet on white plate,
                 traditional Swedish Christmas table setting, red tablecloth,
                 lingonberries and dill garnish, lit candles, tomte decoration,
                 spruce branches, warm golden lighting, snowy window in background,
                 cozy Swedish jul atmosphere, high quality, appetizing"

Stage 5 (Generation): Gemini Imagen 3
→ Result: Christmas-themed salmon presentation for marketing
```

**Evaluation**:
- Product preservation: ___ / 5 (salmon recognizable and appetizing)
- Cultural authenticity: ___ / 5 (Swedish jul elements accurate)
- Visual quality: ___ / 5 (food photography quality)
- Brand suitability: ___ / 5 (usable for marketing)
- Processing time: ___ seconds
- Total cost: $___

#### TC-002: Caviar + Påsk + Elements Mode

**Input Photo**: Red caviar in glass jar
**Holiday**: Påsk (Easter)
**Mode**: Elements
**B2B Client**: Рыбная фабрика

**Expected Elements**:
- Easter table setting with pastel colors
- Spring flowers (daffodils, tulips)
- Easter eggs with Swedish patterns
- Bright, spring atmosphere
- Traditional påsk decorations

**Pipeline Test**:
```
Stage 1 (Vision): Gemini Flash Vision
→ Output: [caviar jar description]

Stage 3 (Idea): Gemini 1.5 Flash
→ Easter table setting idea + prompt

Stage 5 (Generation): Gemini 2.5 Flash
→ Easter-themed caviar presentation
```

#### TC-003: Kitchen Furniture + Midsommar + Style Transfer

**Input Photo**: Modern white kitchen cabinets
**Holiday**: Midsommar
**Mode**: Style Transfer
**B2B Client**: Производитель кухонной мебели

**Expected Transformation**:
- Bright summer daylight through windows
- Midsummer flowers everywhere (daisies, wildflowers)
- Swedish flag colors accents (blue and yellow)
- Maypole visible through window
- Fresh, cheerful summer atmosphere
- Green nature visible outside

**Pipeline Test**:
```
Stage 1 (Vision): Gemini Pro Vision
→ Output: [modern kitchen description]

Stage 3 (Idea): Gemini 1.5 Pro
→ Midsummer kitchen transformation idea

Stage 5 (Generation): Gemini Imagen 3
→ Summer-transformed kitchen for catalog
```

#### TC-004: Dining Table + Jul + Elements Mode

**Input Photo**: Wooden dining table with chairs
**Holiday**: Jul
**Mode**: Elements
**B2B Client**: Производитель мебели

**Expected Elements**:
- Swedish Christmas table setting (red runner, candles)
- Traditional jul decorations on table
- Warm candlelight
- Snowy evening view through windows
- Cozy, festive atmosphere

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

1. **Product Preservation** (for B2B products)
   - Product recognizable: ___/5
   - Product appeal maintained: ___/5
   - Product details intact: ___/5
   - Brand compatibility: ___/5

2. **Cultural Authenticity**
   - Swedish holiday traditions accurate: ___/5
   - Visual elements appropriate: ___/5
   - Cultural sensitivity: ___/5
   - Authenticity vs stereotypes: ___/5

3. **Visual Quality**
   - Resolution: ___/5
   - Color accuracy: ___/5
   - Lighting: ___/5
   - Composition: ___/5
   - Professional photography look: ___/5
   - Artifacts/glitches: ___/5 (reverse)

4. **Marketing Suitability** (B2B focus)
   - Usable for advertising: ___/5
   - Conveys festive mood: ___/5
   - Product presentation quality: ___/5
   - Brand alignment: ___/5

5. **Prompt Relevance**
   - Generated idea creativity: ___/5
   - Prompt clarity: ___/5
   - Result matches prompt: ___/5

6. **B2B Client Satisfaction** (subjective)
   - Would use for marketing: Yes/No
   - Meets professional standards: ___/5
   - Worth the cost: ___/5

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

**Minimum Acceptable Performance (MVP - Free Tier with Watermark)**:
- ✅ Processing time < 15 seconds
- ✅ Cost per image < $0.05
- ✅ Product preservation ≥ 3/5
- ✅ Cultural authenticity ≥ 4/5
- ✅ Visual quality ≥ 3/5
- ✅ Marketing suitability ≥ 3/5
- ✅ API success rate ≥ 95%

**Premium Target Performance (Paid B2B Tier)**:
- ✅ Processing time < 10 seconds
- ✅ Cost per image < $0.10
- ✅ Product preservation ≥ 4/5
- ✅ Cultural authenticity ≥ 4.5/5
- ✅ Visual quality ≥ 4/5
- ✅ Marketing suitability ≥ 4.5/5
- ✅ Professional photography quality ≥ 4/5
- ✅ API success rate ≥ 98%

**B2B Client Expectations**:
- ✅ Result usable in marketing materials without editing
- ✅ Product clearly recognizable and appealing
- ✅ Swedish cultural elements authentic (не стереотипы)
- ✅ High enough quality for social media, websites, print catalogs

---

## Risk Mitigation

### Potential Issues

1. **API Rate Limits**
   - Solution: Implement queuing system, fallback models

2. **Cost Overruns**
   - Solution: Set per-user daily limits, optimize prompts, monitor spending

3. **Poor Product Preservation**
   - Solution: Enhance prompts to emphasize product preservation
   - Use ControlNet for product layout preservation
   - Adjust generation parameters (guidance scale)

4. **Cultural Inaccuracy**
   - Solution: Pre-validated prompt templates, manual review
   - Consult with Swedish cultural experts
   - Avoid stereotypes, focus on authentic traditions

5. **Slow Processing**
   - Solution: Parallel processing where possible, caching
   - Use faster models (Gemini 2.5 Flash) for free tier
   - Premium tier gets slower but higher quality models

6. **Product Looks Unappetizing** (for food)
   - Solution: Food photography-specific prompts
   - Reference professional food styling
   - Lighting and composition optimization

7. **Brand Incompatibility**
   - Solution: Allow brand color customization
   - Option to upload brand guidelines
   - Manual approval workflow for B2B clients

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

## B2B Product Examples & Prompts

### Fish Products (Рыбная фабрика)

**Product Type**: Fresh salmon, caviar, smoked fish, seafood

**Jul (Christmas) Prompt Strategy**:
```
Product: [salmon/caviar/etc]
Context: Swedish Christmas table
Elements:
- Traditional red tablecloth
- Candles (advent or lucia)
- Lingonberries, dill garnish
- Tomte decorations nearby
- Warm evening lighting
- Snowy window view
- Christmas spruce branches

Photography style: Professional food photography, appetizing, high-end restaurant quality
```

**Midsommar Prompt Strategy**:
```
Product: [salmon/caviar/etc]
Context: Swedish Midsummer outdoor feast
Elements:
- Bright summer daylight
- Wildflowers (daisies, buttercups)
- Swedish flag colors (blue/yellow accents)
- Outdoor table setting
- Fresh herbs
- Green nature background

Photography style: Fresh, bright, summery, outdoor dining
```

### Kitchen Furniture (Производитель мебели)

**Product Type**: Kitchen cabinets, dining tables, chairs, islands

**Jul (Christmas) Prompt Strategy**:
```
Product: [kitchen/table/etc]
Context: Swedish Christmas home
Elements:
- Warm candlelight
- Christmas decorations on surfaces
- Red textile accents (runner, napkins)
- Snowy evening through windows
- Cozy, lived-in feel
- Traditional jul details

Photography style: Interior design magazine, cozy, aspirational, Scandinavian design
```

**Midsommar Prompt Strategy**:
```
Product: [kitchen/table/etc]
Context: Swedish Midsummer celebration
Elements:
- Bright summer daylight flooding in
- Flower arrangements (midsummer bouquets)
- Blue and yellow accents
- Fresh, airy atmosphere
- Nature visible through windows
- Light, cheerful mood

Photography style: Bright Scandinavian interior, summery, fresh, inviting
```

### Beverages (Brewery, Winery)

**Product Type**: Beer, wine, aquavit, spirits

**Midsommar Example**:
```
Product: Beer bottles/cans
Context: Swedish Midsummer outdoor celebration
Elements:
- Outdoor table setting
- Maypole visible in background
- Midsummer flowers
- Blue/yellow Swedish flag
- Summer meadow setting
- People celebrating (blurred background)

Photography style: Lifestyle product photography, festive, social, summery
```

---

## Target B2B Clients

### Primary Targets

1. **Food & Beverage Industry**
   - Fish processing companies
   - Breweries and wineries
   - Food retailers
   - Restaurants and catering
   - Specialty food producers

2. **Home & Furniture**
   - Kitchen furniture manufacturers
   - Home decor brands
   - Interior design companies
   - Scandinavian design brands

3. **Retail & E-commerce**
   - Holiday gift retailers
   - Specialty food stores
   - Online marketplaces
   - Subscription box companies

4. **Marketing Agencies**
   - Agencies serving Swedish brands
   - Seasonal campaign specialists
   - Social media management
   - Content creation services

### Use Case Scenarios

**Scenario 1: Seasonal Product Launch**
- Fish company launching Christmas caviar collection
- Need 10 product images for website and social media
- Budget: $5-10 per image (with watermark removal)
- Timeline: 1 week before campaign launch

**Scenario 2: Social Media Content**
- Brewery creating Midsommar campaign
- Need 20+ images for Instagram/Facebook
- Budget: Free tier with watermark OK for testing
- Timeline: Ongoing content creation

**Scenario 3: E-commerce Catalog**
- Furniture company updating seasonal catalog
- Need 50+ images across different holidays
- Budget: $500-1000 for high-quality, no watermark
- Timeline: 2-3 weeks

**Scenario 4: Marketing Agency Batch Processing**
- Agency managing 10 clients' holiday campaigns
- Need 100+ images per month
- Budget: API access, pay per use
- Timeline: Ongoing monthly

---

**Last Updated**: 2025-11-16
**Next Review**: After Phase 1 completion
**Focus**: B2B product photography without people
