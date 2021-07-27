### simple Unit Test in Python
Assume we have main.py and we want to test its methods.its is so simple just create test_main.py and write below in file. Attention to file name it should be like test_[your test case].py
```
write these intpo file
import unittest
import tensorrt_infer 

class testClass(unittest.TestCase):
    def test_add(self):
        result=tensorrt_infer.add(1,2)
        self.assertEqual(result,3)
         

if __name__=='__main__':
    unittest.main()
```