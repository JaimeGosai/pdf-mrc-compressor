# pdf-mrc-compressor
Python pipeline that compresses scanned PDFs using Mixed Raster Content (MRC) encoding. Splits each page into text, background, and mask layers — compressed separately as JPEG and JBIG2 — then reassembles into a compact PDF/A-2b file. Supports PDF, TIFF, JPEG, and PNG inputs.
