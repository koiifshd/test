public static void TextBox(int row, int col, int width, int height, String text){
    int area = width * height;
    if (text.length() < area){
      for (int i = 0; i < area - text.length();i++){
        text += " ";
      }
    }
    for (int r = 0; r < height; r++){
      drawText(text.substring(r * width, (r + 1) * width), r, col);
    }
  }
