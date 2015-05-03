this sample program shows how to add one model and its elements to the viewer, and single texture with the line output which tracks id of a texture.


    void main(void) {

        HGLRC myGLRC;
        HDC myDC;

        // your procedure for context cration
        myStartOpenGL(&myGLRC, &myDC); 
        
        // initialize the viewing window and set path where files will be stored
        glv::init("./glv_files/", myGLRC, myHDC);         
        glv::show(); // show the viewer window
   
        // create your buffer with 8 vertices = cube
        GLuint vertBuf = myCubeVertexBuffer(); 
        // add the model into viewer and assign it with caption
        glv::setModel("Test Cube Model", 8, vertBuff); 
  
        // get the buffer with indexes = 16 triangles for cube
        GLuint indexBuf = myCubeIndexBuffer(); 
        // specify how elements will be rendered in the viewer
        glv::modelElement("Test Cube Model", GL_TRIANGLES, 16, indexBuff); 
  
        // load your texture
        Gluint texID = myLoadNiceTexture(); 
        // enable to display a texture defining it's ID
        glv::setTexture("Some Nice Texture", texID); 
  
        // set a value tracker to watch the variable 
        glv::setLine("Texture ID", "texture id is %u", &texID); 'texID'
  
        while(true)
            ; // loop this thread forever and view resources
    };