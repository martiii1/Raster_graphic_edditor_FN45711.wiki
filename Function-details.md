# Класове и методи  
***
## ImageData:  
* ImageData() - Конструкторът създава празна снимка
* char *getFileName() - Връща името на съответната снимка.
* void loadImage(char *FileName) - Зарежда снимката с подаденото в като аргумент име.
* void delImage() Изтрива всички динамично заделени елементи от снимката.
* void writeMatrixToFile(std::ofstream &file) Записва матрицата на снимката в дадения като аргумент файл.
* void rotateImageLeft() Завърта матрицата на снимката наляво.
* void rotateImageRight() Завърта матрицата на снимката надясно.
* void saveImageToFile() Запазва снимката в оригиналния и файл.
* void saveAsImageToFile() Запазва снимката в нов файл с име дадено от потребителя.
* void makeImageGrayscale()
* void makeImageMonochrome()
* void makeImageNegative();
* void createCollage(ImageData &image1, ImageData &image2,const char *outImageName, bool isVertical) Създава нова снимка(колаж) с име outImageName, образувана от image1 и image2, съединени вертикално(isVertical = true) или хоризонтално (isVertical = false).  
## Session:
  


