```
import opencv as cv
import sys
import time
from PyQt5 import QtCore
from PyQt5.QtWidgets import QApplication, QWidget 


class WorkerThread(QtCore.QObject):
    signalExample = QtCore.pyqtSignal(str, int)
 
    def __init__(self):
        super().__init__()
 
    @QtCore.pyqtSlot()
    def run(self):
        while True:
            # Long running task ...
            print('worker')
            self.signalExample.emit("leet", 1337)
            time.sleep(2)
    @QtCore.pyqtSlot()
    def playFinieshed(self):
        print('finidhed')            


class Player(QtCore.QObject):
    signalExample = QtCore.pyqtSignal(str, int)
    playCompleted = QtCore.pyqtSignal()
    
 
    def __init__(self):
        super().__init__()
 
    @QtCore.pyqtSlot()
    def play(self):
        # Long running task ...
        print('play')
        time.sleep(2)
        self.playCompleted.emit()


app = QApplication(sys.argv)
player=Player() 


# window = QWidget()
# window.show() # IMPORTANT!!!!! Windows are hidden by default.
worker = WorkerThread()
workerThread = QtCore.QThread()
workerThread.started.connect(worker.run)  # Init worker run() at startup (optional)

worker.moveToThread(self.workerThread,QtCore.Qt.ConnectionType.DirectConnection)  # Move the Worker object to the Thread object
player.playCompleted.connect(worker.playFinieshed)
worker.signalExample.connect(player.play)  # Connect your signals/slots
workerThread.start()
# Start the event loop.
app.exec_()
```
use QtCore.Qt.ConnectionType.DirectConnection in the case of objects lives in different Threads

