To Compile with AddressSanitizer on OSX:
>  CXXFLAGS="-fsanitize=address -O1 -fno-omit-frame-pointer -g" CFLAGS="-fsanitize=address -O1 -fno-omit-frame-pointer -g" BUILD=debug LD=/usr/bin/clang LDFLAGS="-fsanitize=address" make -j4   

To Compile with MemorySanitizer on Linux:
>   CXXFLAGS="-fsanitize=memory -O1 -fno-omit-frame-pointer -g" CFLAGS="-fsanitize=memory -O1 -fno-omit-frame-pointer -g" BUILD=debug LD=/usr/bin/clang LDFLAGS="-fsanitize=memory" make -j4   
