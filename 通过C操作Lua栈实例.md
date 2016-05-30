<pre>
void operate2(lua_State *L){
    char buff[256] = "width=100;height=200;background={r=0.30, g=0.10, b=0};";
    
    /*
     luaL_loadbuffer载入并编译内存中的一段Lua代码，
     然后作为一个代码块(称为chunk)压入栈中，其中的最
     后一个参数作为代码块的名称用于调试。
     
     lua_pcall从栈顶取得函数并执行，如果出错，则返
     回一个非0值并把错误信息压入栈顶。
     
     lua_pcall传入4个参数。其中第二个参数为调用lua
     函数时的参数个数，第三个参数表示lua函数的返回值
     个数，第四个参数表示错误处理函数在栈上的索引。
     */
    int error = luaL_loadbuffer(L, buff, strlen(buff), "line") || lua_pcall(L, 0, 0, 0);
    
    if (error) {
        fprintf(stderr, "%s", lua_tostring(L, -1));
        lua_pop(L, 1);
    }
    
    
    lua_getglobal(L, "width");      /* lua_getglobal将所指定的全局变量的值放在栈顶。*/
    lua_getglobal(L, "height");
    if (!lua_isnumber(L, -2)) {
        _error(L, "'width' should be a number\n");
    }
    if (!lua_isnumber(L, -1)) {
        _error(L, "'height' should be a number\n");
    }
    printf("width=%ld\n", lua_tointeger(L, -2));
    printf("height=%ld\n", lua_tointeger(L, -1));
    
    lua_getglobal(L, "background");
    if (!lua_istable(L, -1)) {
        _error(L, "'background' is not a table");
    }
    
    //以下读取background.r值
    lua_getfield(L, -1, "r");       /* lua_getfield将栈指定位置的table的指定key值给取出来，放在栈顶。*/
    printf("background.r=%f\n", lua_tonumber(L, -1));
    lua_pop(L, 1);
    
    //以下读取background.g值
    lua_pushstring(L, "g");
    lua_gettable(L, -2);            /* 这里lua_pushstring与lua_gettable操作相当于lua_getfield。 */
    printf("background.g=%f\n", lua_tonumber(L, -1));
    lua_pop(L, 1);
    
    //以下修改background.b值为0.8
    lua_pushstring(L, "b");
    lua_pushnumber(L, 0.8);
    lua_settable(L, -3);            /* lua_settable将栈顶第一个元素做key，第二个元素做value，设置到指定栈位置table的key、value值，同时弹出栈顶的2个元素*/
    
    //以下修改background.g值为0.5
    lua_pushnumber(L, 0.5);
    lua_setfield(L, -2, "g");       /* lua_setfield相当于上面的压入key、value后settable。它将栈顶的第一个元素做为value，设置到指定栈位置table的指定值。同时弹出栈顶元素。*/
    
    
    //以下设置lua全局变量foreground={r=0.1, g=0.2, b=0.3}
    lua_newtable(L);                /* lua_newtable新建一个table并压入栈顶*/
    lua_pushnumber(L, 0.1);
    lua_setfield(L, -2, "r");
    lua_pushnumber(L, 0.2);
    lua_setfield(L, -2, "g");
    lua_pushnumber(L, 0.3);
    lua_setfield(L, -2, "b");
    lua_setglobal(L, "foreground"); /* lua_setglobal弹出栈顶元素赋值给指定的全局变量*/

    //以下通过调用lua来打印出上面设置的全局foreground的值
    char buff2[256] = "print(string.format(\"width=%d, foreground={r=%f, g=%f, b=%f}\", width, foreground.r, foreground.g, foreground.b))";
    error = luaL_loadbuffer(L, buff2, strlen(buff2), "line") || lua_pcall(L, 0, 0, 0);
    if (error) {
        fprintf(stderr, "%s", lua_tostring(L, -1));
        lua_pop(L, 1);
    }
}
</pre>
