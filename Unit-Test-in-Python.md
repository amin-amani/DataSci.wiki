we have main.py to test
create file near your python file neme it to test_main.py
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