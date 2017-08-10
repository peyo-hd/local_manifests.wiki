Apply following patch

    external/libweave/Android.mk
    @@ line 24 @@ libweaveCommonCFlags := \
            -Wall -Wextra -Werror \
            -Wno-missing-field-initializers \
            -Wno-unused-parameter \
    +       -Wno-unused-lambda-capture
     
     libweaveCommonCppFlags :=
 

