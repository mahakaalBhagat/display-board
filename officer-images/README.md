# Officer Images Directory Structure

This directory contains the images for Indian Army Officers.

## How to Add Images for an Officer

1. **Create a folder** with the officer's kebab-case name in this directory:
   ```
   public/officer-images/officer-name/
   ```
   
   Example: `public/officer-images/sam-manekshaw/`

2. **Add images** to the folder with sequential numbering:
   ```
   1.jpg
   2.jpg
   3.jpg
   4.jpg
   5.jpg
   ```
   
   The system will automatically load images in numerical order until it finds a gap.

3. **In the Add Officer form**, enter the folder name (e.g., `sam-manekshaw`)

4. **The system will automatically**:
   - Detect all images in the folder
   - Load them in order (1.jpg, 2.jpg, 3.jpg...)
   - Display them in the slideshow (5-second rotation)
   - Support keyboard navigation (arrow keys)
   - Cache the image list for better performance

## Current Folders

- sam-manekshaw/
- abdul-hameed/
- vikram-batra/
- arun-kheterpal/
- krishna-rao/
- rajendra-nath/
- dhyan-chand/
- jfr-jacob/
- bipin-rawat/
- richpal-singh/
- sundarji/
- anand-mishra/
- pradeep-naravane/
- manoj-pandey/
- deepak-joshi/

## Image Naming Convention

Images MUST be named sequentially starting from 1:
- ✓ 1.jpg, 2.jpg, 3.jpg, 4.jpg, 5.jpg
- ✗ image1.jpg, photo1.jpg (Won't be recognized)
- ✗ 01.jpg, 02.jpg (Must use 1, 2, 3... without leading zeros)

## Tips

- Supported formats: JPG, PNG, WebP
- Image size: Recommended 1024x1024px or larger
- The loader stops when it can't find consecutive numbers
  - If you have: 1.jpg, 2.jpg, 4.jpg (missing 3.jpg), it will only load 1.jpg and 2.jpg
- Image lists are automatically cached in browser localStorage for better performance

## Troubleshooting

If images aren't showing:
1. Check the folder name matches exactly (lowercase, hyphenated)
2. Ensure images are numbered: 1.jpg, 2.jpg, 3.jpg (no gaps)
3. Clear browser cache/localStorage and refresh
4. Check browser console for error messages
