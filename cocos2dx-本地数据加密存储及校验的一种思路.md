[参考文章](http://blog.csdn.net/u012945598/article/details/22696575 )

以下代码将key, value组合成一个字符串并生成sha1摘要码。
<pre>
std::string cypto_key_value(const char* key, const char *value) {
    char code[256], cypto[64];
    sprintf(code, "%s, %s", key, value);
	SHA1* sha1 = new SHA1();
	sha1->addBytes( code, (int)strlen( code ) );
	unsigned char* digest = sha1->getDigest();
    std::string str;
    int l = 20;
    while( l > 0 )
	{
		sprintf(cypto, "%02x", *digest );
        str += cypto;
		l--;
		digest++;
	}
    
	delete sha1;
    return str;
}

</pre>
将Key, Value和对应的摘要码本地保存，每次需要校验时，均去检查新生成的校验码是否能匹配本地存储的校验码。

* 遗留问题
# 只能做数据有效性校验，当数据被更改过后，无法读取回原来的值。解决办法：可以考虑将value值（v0表示）和hash码按一定次序拼成一个字符串存储，校验时将字符串还原成value值(v1)和hash码，检查hash码如果发现不匹配，则将v1再做一次检测，校验成功则证明玩家只改过value值，可以返回并写入新的v1值。如果校验失败则证明玩家将hash也改过，直接返回0。
