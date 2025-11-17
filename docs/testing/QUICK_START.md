# Quick Start - AI Pipeline Testing

> **Goal**: Run your first test in 15 minutes
> **Prerequisites**: Google AI API key, test image from client

---

## Step-by-Step: Your First Test

### 1. Get API Key (5 min)

**Google AI Studio** (for Gemini):
1. Go to https://makersuite.google.com/app/apikey
2. Click "Create API Key"
3. Copy the key
4. Save it securely

```bash
# Add to .env file (create if doesn't exist)
echo "GOOGLE_AI_API_KEY=your_key_here" > .env
```

---

### 2. Prepare Test Image (2 min)

**From Fish Factory**:
```bash
# Place your salmon or caviar image here
docs/testing/test-assets/fish-factory/salmon-01.jpg
```

**From Furniture Manufacturer**:
```bash
# Place your kitchen or table image here
docs/testing/test-assets/furniture/kitchen-01.jpg
```

**Image Requirements** (quick check):
- ✅ Format: JPG, PNG, or WEBP
- ✅ Size: > 1MB, < 10MB
- ✅ Resolution: at least 1920x1080px
- ✅ Content: Clear, well-lit product/furniture

---

### 3. Run Manual Test (8 min)

We'll test **COMB-2** (recommended MVP combination):
- Stage 1: Gemini Flash Vision
- Stage 3: Gemini 1.5 Flash
- Stage 5: Gemini 2.5 Flash

#### Option A: Using Web Interface (Easiest)

**Google AI Studio**: https://makersuite.google.com

**Stage 1 - Analyze Image**:
1. Select "Gemini 1.5 Flash"
2. Click "Upload Image" → select your test image
3. Paste this prompt:
```
Analyze this photo in detail for product photography. Describe:
1. Main subject (product type, appearance, colors)
2. Visual elements (textures, presentation style)
3. Background and setting
4. Lighting and mood
5. Notable details

Be specific and detailed. This is for [fish/furniture] product.
```
4. Click "Run" → Copy the description

**Stage 3 - Generate Idea & Prompt**:
1. New chat with "Gemini 1.5 Flash"
2. Paste this prompt (replace [DESCRIPTION] with output from Stage 1):
```
Photo description: [DESCRIPTION FROM STAGE 1]

Holiday: Swedish Christmas (Jul)
Traditional elements: tomte (Swedish gnome), lucia candles, julbock (Yule goat),
spruce branches, lingonberries, red and white colors

Mode: Add festive elements (preserve original product)

Task:
1. Generate a creative idea for adding Swedish Jul elements to this photo
2. Create a detailed image generation prompt that:
   - Preserves the product exactly as it is
   - Adds authentic Swedish Christmas elements around it
   - Specifies professional photography quality
   - Includes specific lighting, colors, atmosphere

Format your response as:
IDEA: [your creative idea]
PROMPT: [detailed generation prompt]
```
3. Click "Run" → Copy the PROMPT section

**Stage 5 - Generate Image**:
1. Go to: https://imagen.research.google.com (or Gemini image generation)
2. Upload your original image
3. Paste the PROMPT from Stage 3
4. Click "Generate"
5. Download the result

#### Option B: Using Python Script (If comfortable with code)

Create `test_pipeline.py`:
```python
import os
from google import generativeai as genai
from PIL import Image

# Configure API
genai.configure(api_key=os.environ['GOOGLE_AI_API_KEY'])

# Stage 1: Image Analysis
def analyze_image(image_path):
    model = genai.GenerativeModel('gemini-1.5-flash')

    img = Image.open(image_path)

    prompt = """Analyze this photo in detail for product photography. Describe:
    1. Main subject (product type, appearance, colors)
    2. Visual elements (textures, presentation style)
    3. Background and setting
    4. Lighting and mood
    5. Notable details

    Be specific and detailed."""

    response = model.generate_content([prompt, img])
    return response.text

# Stage 3: Idea Generation
def generate_idea(description, holiday='jul'):
    model = genai.GenerativeModel('gemini-1.5-flash')

    prompt = f"""Photo description: {description}

Holiday: Swedish Christmas (Jul)
Mode: Add festive elements

Task:
1. Generate a creative idea for adding Swedish Jul elements
2. Create a detailed image generation prompt that preserves the product

Format as:
IDEA: [creative idea]
PROMPT: [generation prompt]"""

    response = model.generate_content(prompt)
    return response.text

# Run test
image_path = 'docs/testing/test-assets/fish-factory/salmon-01.jpg'

print("Stage 1: Analyzing image...")
description = analyze_image(image_path)
print(f"Description:\n{description}\n")

print("Stage 3: Generating idea...")
idea_and_prompt = generate_idea(description)
print(f"Idea & Prompt:\n{idea_and_prompt}\n")

print("\nNext: Use the PROMPT section to generate image in Imagen")
```

Run:
```bash
python test_pipeline.py
```

---

### 4. Evaluate Result (3 min)

Quick evaluation checklist:

**Product Preservation** (most important):
- [ ] Product is clearly visible
- [ ] Product looks recognizable
- [ ] Product appears appealing
- **Score**: ___/5

**Cultural Authenticity**:
- [ ] Swedish elements look authentic (not stereotypical)
- [ ] Traditional jul items present (tomte, candles, etc)
- [ ] Color scheme appropriate (red, white, green)
- **Score**: ___/5

**Visual Quality**:
- [ ] Looks professional
- [ ] Good lighting
- [ ] No obvious AI artifacts
- **Score**: ___/5

**Would you use this?**: ✅ Yes / ❌ No / ⚠️ Maybe

**Notes**:
```
[What worked well, what didn't]
```

---

### 5. Record Results (2 min)

**Quick Record** (save in a text file or spreadsheet):

```
Test: TC-001
Date: [today]
Image: salmon-01.jpg
Holiday: Jul
Mode: Elements
Combination: COMB-2

Scores:
- Product preservation: ___/5
- Cultural authenticity: ___/5
- Visual quality: ___/5
- Overall: ___/5

Would use: Yes/No

Time: ~___ seconds
Cost: ~$0.02 (estimated)

Notes: [your observations]
```

---

## Success! What's Next?

### If Result Was Good (≥3/5):
1. ✅ Test with 2-3 more images
2. ✅ Try different holidays (Påsk, Midsommar)
3. ✅ Test COMB-3 for comparison (higher quality)
4. ✅ Share results with client for feedback

### If Result Needs Improvement (<3/5):
1. 🔄 Adjust the Stage 3 prompt:
   - Be more specific about product preservation
   - Add "keep [product] exactly as is" emphasis
   - Specify lighting details more clearly

2. 🔄 Try COMB-3 (higher quality models):
   - Gemini Pro Vision (Stage 1)
   - Gemini 1.5 Pro (Stage 3)
   - Imagen 3 (Stage 5)

3. 🔄 Try different processing mode:
   - Elements Mode → preserves product better
   - Style Transfer → more creative but riskier

---

## Common First-Test Issues

### Issue: Product looks distorted
**Fix**: Modify Stage 3 prompt to emphasize:
```
CRITICAL: Preserve the [salmon/kitchen] EXACTLY as it appears.
Only add decorative holiday elements AROUND it.
Do not modify, distort, or alter the product itself.
```

### Issue: Too many/overwhelming decorations
**Fix**: Specify "subtle and tasteful":
```
Add subtle Swedish Christmas elements that complement
but don't overpower the product. Professional, elegant styling.
```

### Issue: Doesn't look Swedish, looks generic
**Fix**: Be very specific:
```
Traditional Swedish jul elements:
- Tomte (Swedish Christmas gnome, NOT Santa)
- White Lucia candles (NOT red)
- Julbock (Swedish Yule goat straw ornament)
- Lingonberries (NOT cranberries)
- Spruce, NOT pine
```

### Issue: AI artifacts visible
**Fix**: Try higher quality model (Imagen 3) or add:
```
photorealistic, professional photography, high quality,
sharp focus, no artifacts, 4K resolution
```

---

## Quick Reference: Holidays

### Jul (Christmas)
- **Colors**: Red, white, green, gold
- **Elements**: Tomte, lucia candles, julbock, spruce
- **Mood**: Warm, cozy, candlelit
- **Setting**: Indoor, snowy evening

### Påsk (Easter)
- **Colors**: Pastel yellow, green, pink, white
- **Elements**: Easter eggs (Swedish patterns), spring flowers, påskkärringar
- **Mood**: Fresh, bright, spring
- **Setting**: Bright daylight, spring

### Midsommar (Midsummer)
- **Colors**: Blue, yellow (Swedish flag), green, white
- **Elements**: Maypole, wildflowers, Swedish flag
- **Mood**: Bright, joyful, outdoor
- **Setting**: Bright summer day, nature

---

## Time & Cost Estimates

**Per test** (COMB-2):
- Time: ~8-10 seconds total
- Cost: ~$0.02 per image
- Manual effort: ~15 min first time, ~5 min once practiced

**For 10 tests**:
- Total time: ~1-2 hours
- Total cost: ~$0.20
- Good for initial evaluation

**For 50 tests** (full Phase 1-2):
- Total time: ~4-6 hours
- Total cost: ~$1-2
- Enough for complete model comparison

---

## Need Help?

**Documentation**:
- Full test plan: `/docs/AI_PIPELINE_TEST_PLAN.md`
- Detailed setup: `/docs/testing/TEST_SETUP_GUIDE.md`
- Results template: `/docs/testing/TEST_RESULTS_TEMPLATE.md`

**Common Questions**:
- Q: Which combination to start with?
  - A: COMB-2 (fastest, cheapest, good quality)

- Q: How many tests before I can decide?
  - A: Minimum 6 images (3 per client, 2 holidays each)

- Q: What if I don't have Google AI access?
  - A: Can use OpenAI DALL-E or Replicate instead

---

**Good luck with your first test!** 🚀

Report your results and we'll help optimize the prompts for better outcomes.
