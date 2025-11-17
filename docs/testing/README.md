# Testing Directory - Sellabrate AI Pipeline

> **Purpose**: AI model testing infrastructure for Sellabrate project
> **Status**: Ready for Phase 1 testing
> **Last Updated**: 2025-11-16

---

## Overview

This directory contains everything needed to test and validate the AI pipeline for Sellabrate's holiday photo processing system.

**Key Goals**:
1. Select optimal AI models for each pipeline stage
2. Validate quality with real B2B client images
3. Measure performance (time, cost, quality)
4. Ensure cultural authenticity of Swedish holiday elements

---

## Directory Structure

```
testing/
├── README.md                       # This file - Overview
├── QUICK_START.md                  # Start testing in 15 minutes
├── TEST_SETUP_GUIDE.md             # Detailed setup instructions
├── TEST_RESULTS_TEMPLATE.md        # Template for recording results
│
├── test-assets/                    # Test images from clients
│   ├── fish-factory/               # Рыбная фабрика images
│   │   ├── README.md
│   │   ├── salmon-01.jpg           # (add your images here)
│   │   ├── caviar-01.jpg
│   │   └── ...
│   │
│   └── furniture/                  # Производитель кухонь images
│       ├── README.md
│       ├── kitchen-01.jpg          # (add your images here)
│       ├── table-01.jpg
│       └── ...
│
└── test-results/                   # Test outputs
    ├── 2025-11-16_test-run-1/
    │   ├── results.json
    │   ├── TC-001_salmon_jul.jpg
    │   └── ...
    └── ...
```

---

## Quick Links

**🚀 Start Here**:
- [QUICK_START.md](./QUICK_START.md) - Run your first test in 15 minutes

**📖 Full Documentation**:
- [TEST_SETUP_GUIDE.md](./TEST_SETUP_GUIDE.md) - Complete setup instructions
- [AI_PIPELINE_TEST_PLAN.md](../AI_PIPELINE_TEST_PLAN.md) - Detailed test plan (main doc)

**📋 Templates**:
- [TEST_RESULTS_TEMPLATE.md](./TEST_RESULTS_TEMPLATE.md) - Record your results

**📂 Test Assets**:
- [Fish Factory README](./test-assets/fish-factory/README.md) - Image requirements
- [Furniture README](./test-assets/furniture/README.md) - Image requirements

---

## Testing Phases

### Phase 1: Single Model Tests (Week 1)
**Status**: 🟡 Ready to start
**Goal**: Evaluate individual models
**Tests**: 6 images × 3 model comparisons = ~18 tests
**Time**: ~4-6 hours
**Cost**: ~$20-30

**Models to test**:
- Vision: Gemini Pro Vision vs Flash Vision
- LLM: Gemini 1.5 Flash vs 1.5 Pro
- Generation: Imagen 3 vs 2.5 Flash

### Phase 2: Full Pipeline Tests (Week 2)
**Status**: ⚪ Pending Phase 1
**Goal**: Test complete combinations
**Tests**: 12 images × 3 combinations = 36 tests
**Time**: ~8-12 hours
**Cost**: ~$50-100

**Combinations**:
- COMB-1: Pro + Flash + Imagen 3
- COMB-2: Flash + Flash + 2.5 Flash ⭐
- COMB-3: Pro + Pro + Imagen 3 💎

### Phase 3: Client Validation (Week 3)
**Status**: ⚪ Pending Phase 2
**Goal**: Real client feedback
**Tests**: 3-5 best results shown to clients
**Time**: ~2-4 hours (mostly client meetings)
**Cost**: ~$30-50

---

## How to Use This Testing Infrastructure

### For First-Time Testing

1. **Read** [QUICK_START.md](./QUICK_START.md)
2. **Get** Google AI API key
3. **Add** test images to `test-assets/` folders
4. **Run** your first test (15 min)
5. **Record** results using the template

### For Systematic Testing

1. **Read** [TEST_SETUP_GUIDE.md](./TEST_SETUP_GUIDE.md)
2. **Prepare** all test images according to client READMEs
3. **Follow** Phase 1 → Phase 2 → Phase 3 process
4. **Document** every test using results template
5. **Analyze** and select best model combination

---

## Current Status

### Test Assets
- **Fish Factory**: ⚪ Awaiting images
- **Furniture**: ⚪ Awaiting images

**Next Action**: Add client reference images to respective folders

### API Keys
- **Google AI (Gemini)**: ⚪ Need to configure
- **OpenAI (optional)**: ⚪ Optional for comparison
- **Replicate (optional)**: ⚪ Optional for SDXL

**Next Action**: Obtain API keys and add to `.env`

### Test Results
- **Phase 1**: ⚪ Not started
- **Phase 2**: ⚪ Not started
- **Phase 3**: ⚪ Not started

**Next Action**: Run first test following QUICK_START

---

## Success Criteria

### Minimum (MVP - Free Tier)
- ✅ Processing time < 15 seconds
- ✅ Cost per image < $0.05
- ✅ Product preservation ≥ 3/5
- ✅ Cultural authenticity ≥ 4/5
- ✅ Visual quality ≥ 3/5
- ✅ Marketing suitability ≥ 3/5

### Premium (Paid B2B Tier)
- ✅ Processing time < 10 seconds
- ✅ Cost per image < $0.10
- ✅ Product preservation ≥ 4/5
- ✅ Cultural authenticity ≥ 4.5/5
- ✅ Visual quality ≥ 4/5
- ✅ Marketing suitability ≥ 4.5/5
- ✅ Professional photography quality ≥ 4/5

---

## Test Metrics Tracking

### Quantitative Metrics
- Processing time (seconds)
- Cost per image (USD)
- API success rate (%)
- Image resolution (px)

### Qualitative Metrics (1-5 scale)
- Product preservation
- Cultural authenticity
- Visual quality
- Marketing suitability
- Prompt relevance
- B2B client satisfaction

---

## B2B Client Context

### Fish Factory (Рыбная фабрика)
**Products**: Fresh fish, caviar, seafood
**Holidays**: Jul, Påsk, Midsommar
**Use Case**: Marketing materials, social media
**Quality Need**: Professional food photography

### Furniture Manufacturer (Производитель кухонь)
**Products**: Kitchen cabinets, dining tables
**Holidays**: Jul, Midsommar, Påsk
**Use Case**: Seasonal catalogs, e-commerce
**Quality Need**: Interior design magazine quality

---

## Recommended Testing Order

1. **Start Simple** (Day 1):
   - 1 salmon image + Jul + Elements mode
   - Test COMB-2 (fastest, cheapest)
   - Learn the process

2. **Expand Coverage** (Days 2-3):
   - Add caviar, kitchen images
   - Test 2-3 holidays per product
   - Compare COMB-2 vs COMB-3

3. **Refine Prompts** (Days 4-5):
   - Identify what works well
   - Adjust prompts for better results
   - Document best practices

4. **Client Validation** (Week 2):
   - Select best 3-5 results
   - Present to clients
   - Gather feedback
   - Make final adjustments

---

## Common Testing Workflows

### Workflow A: Quick Evaluation
```bash
1. Select 1 image per client (2 total)
2. Test with COMB-2 only
3. One holiday (Jul)
4. Elements mode only
5. Evaluate in 30 minutes
```
**Result**: Quick feasibility check

### Workflow B: Systematic Comparison
```bash
1. Select 3 images per client (6 total)
2. Test with COMB-2 and COMB-3
3. Two holidays (Jul + Midsommar)
4. Both modes (Elements + Style Transfer)
5. Full evaluation over 2 days
```
**Result**: Comprehensive data for decision

### Workflow C: Client-Ready Validation
```bash
1. Use best combination from Workflow B
2. Process 5-10 images per client
3. All relevant holidays
4. Present to clients
5. Iterate based on feedback
```
**Result**: Production-ready configuration

---

## Tips for Effective Testing

### Do's ✅
- Start with QUICK_START guide
- Test incrementally (1-2 images at a time)
- Document every test thoroughly
- Compare apples-to-apples (same image, different models)
- Get client feedback early and often
- Track costs carefully

### Don'ts ❌
- Don't skip documentation
- Don't test too many variables at once
- Don't ignore cultural authenticity
- Don't use low-quality test images
- Don't forget to track time and cost
- Don't optimize prematurely (test first)

---

## Support & Resources

### Documentation
- [Main Test Plan](../AI_PIPELINE_TEST_PLAN.md)
- [CLAUDE.md](../../CLAUDE.md) - Full project guide

### External Resources
- [Google AI Studio](https://makersuite.google.com) - Gemini API
- [Imagen Documentation](https://cloud.google.com/vertex-ai/docs/generative-ai/image/overview)
- [OpenAI Platform](https://platform.openai.com) - Alternative
- [Replicate](https://replicate.com) - SDXL alternative

### Swedish Holiday References
- [Visit Sweden - Holidays](https://visitsweden.com/about-sweden/public-holidays/)
- Swedish Cultural Institute
- Traditional Swedish holiday imagery (Google/Pinterest)

---

## Changelog

### 2025-11-16
- Created testing infrastructure
- Added QUICK_START guide
- Added TEST_SETUP_GUIDE
- Added results template
- Created client asset folders
- Ready for Phase 1 testing

---

## Next Actions

**Immediate (This Week)**:
1. [ ] Add Google AI API key to `.env`
2. [ ] Add fish factory test images (3-5 images)
3. [ ] Add furniture test images (3-5 images)
4. [ ] Run first test following QUICK_START
5. [ ] Record results using template

**Short-term (Weeks 2-3)**:
1. [ ] Complete Phase 1 (model evaluation)
2. [ ] Complete Phase 2 (combination testing)
3. [ ] Present results to clients (Phase 3)
4. [ ] Select final model combinations

**Long-term (Month 1-2)**:
1. [ ] Build automated testing script
2. [ ] Create prompt library from learnings
3. [ ] Document best practices in CLAUDE.md
4. [ ] Prepare for production implementation

---

**Ready to start?** → Go to [QUICK_START.md](./QUICK_START.md)

**Need more details?** → See [TEST_SETUP_GUIDE.md](./TEST_SETUP_GUIDE.md)

**Have client images?** → Add to [test-assets/](./test-assets/) folders
