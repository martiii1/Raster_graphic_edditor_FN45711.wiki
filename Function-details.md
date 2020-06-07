# Класове и методи  
***
## ImageData:  
* ImageData() - Конструкторът създава празна снимка
* char *getFileName() - Връща името на съответната снимка.
* void loadImage(char *FileName) - Зарежда снимката с подаденото в като аргумент име.
* void delImage() - Изтрива всички динамично заделени елементи от снимката.
* void writeMatrixToFile(std::ofstream &file) - Записва матрицата на снимката в дадения като аргумент файл.
* void rotateImageLeft() - Завърта матрицата на снимката наляво.
* void rotateImageRight() - Завърта матрицата на снимката надясно.
* void saveImageToFile() - Запазва снимката в оригиналния и файл.
* void saveAsImageToFile() - Запазва снимката в нов файл с име дадено от потребителя.
* void makeImageGrayscale() - Преубразува (матрицата на) цветна снимка в черно-бяла(с нюанси на сиво).
* void makeImageMonochrome() - Преубразува (матрицата на) цветна снимка в черно-бяла(без нюанси на сиво).
* void makeImageNegative() - Преубразува (матрицата на) цветна снимка в нейн негатив.
* void createCollage(ImageData &image1, ImageData &image2,const char *outImageName, bool isVertical) Създава нова снимка(колаж) с име outImageName, образувана от image1 и image2, съединени вертикално(isVertical = true) или хоризонтално (isVertical = false).
  
## Session:
* Session() - Конструкторът създава празна сесия
* void addImage(char *name) - Добавя снимка с посоченото име в текущата сесия.
* void addNewChange(const char* change) - Добавя нова промяна (като текст) в масива с промени в текущата сесия.
* void removeLastChange() - Изтрива последаната промяна (текста) от масива с промени в текуща сесия.
* void printSessionInfo() const - Функцията изпринтва на конзолата информация за текущата сесия (имената на снимките в нея и промените направени до момента)
* void rotateSessionLeft() - Функцията завърта всички снимки в текущата сесия наляво.
* void rotateSessionRight() - Функцията завърта всички снимки в текущата сесия надясно.
* void saveImages() - Запазва всички снимки във файлове с оригиналните им имена.
* void saveImagesAs() - Запазва всички снимки във файлове с имена избрани от потребителя за всяка снимка.
* void grayscaleSession() - Превръща всички снимки в сесията в черно-бели(с нюанси на сиво).
* void monochromeSession() - Превръща всички снимки в сесията в черно-бели(без нюанси на сиво).
* void negativeSession() - Превръща всички снимки в сесията в техни негативи.
* void undoLastChange() - Отменя последните направени промени на сесията.
* void addCollage(const char *image1Name, const char *image2Name, const char *outImageName, bool isVertical) - Финкцията добавя нова снимка(колаж) в сесията. Колажът е образуван от двете снимки подадени като аргументи и е съответно вертикален или хоризонтален в зависимост от последния аргумент.

## ImageEditor:
* void StartImageEditor() - Функцията стартира програмата.
* void showAllSessions() - Функцията показва информацията за всички съществуващи сесии. (функцията е предимно за тестване)


