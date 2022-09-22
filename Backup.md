# Backup

Not used but interesting things

## UI

### V-Scroll table

#### Ver 1

[Source](https://stackoverflow.com/questions/45389540/how-to-display-a-scrollable-list-with-a-substantial-amount-of-widgets-as-items-i), they say use MVC, QListView/QTableView, delegates
  

```py
class QMainWindows():
  QScrollArea(self) sa:
    QFrame(sa) f:
      QVBoxLayout(f) l:
        l.addWidget(QLabel(self)
```


#### Ver 2:

[Source](https://forum.qt.io/topic/54667/qscrollarea-with-list-of-custom-widgets); they say use QListView.QStyledItemDelegate

```py
QWidget:
  QVboxLayout:
    QScrollArea:
      QHBoxLayout[]:
        (QWidget, QWidget)
```

#### Ver 3:

[Teh best](https://www.pythonguis.com/tutorials/pyqt6-qscrollarea/)

```py
QMainWindows():
  QVScrollArea():
    QWidget():
      QVboxLayout():
        QLabel()[]
```

## MVC:

- QItemDelegate - for edit only (view <> model)
- QStyledItemDelegate - 

### RTFM2:
- 5 [QTableView+QStandardItemModel+QItemDelegate](https://www.bogotobogo.com/Qt/Qt5_QTableView_QItemDelegate_ModelView_MVC.php) - 2020, tutorial
- 4 [QTableView+QStyledItemDelegate.paint()](https://www.evileg.com/en/post/624/) - 2020, short tutorial
- 4 [QTableView+QItemDelegate](https://www.pythonfixing.com/2022/02/fixed-custom-widget-on-qitemdelegate.html) - 2022, QA
- 2 [QTableWidget.setCellWidget()](https://forum.qt.io/topic/14198/adding-custom-widgets-to-qtablewidget/2) - 2012, hints, now works
- 4 &rdsh; [QTableWidget.setCellWidget()](https://www.qtcentre.org/threads/33033-Populating-a-QtableWidget-using-a-list-of-custom-widgets) - 2010, "don't add wigets to QTableWidget(); use delegate"
- 2 [QTableWidget.setCellWidget() or +QItemDelegate](https://www.faqcode4u.com/faq/588592/add-custom-widget-to-qtablewidget-cell) - 2016, hints, непонятно
- 2 [QListView+QStyleItemDelegate.paint()](https://stackoverflow.com/questions/44344652/paint-widget-directly-on-qlistview-with-qstyleditemdelegatepaint/45386801) - 2017, low-level gfx
- 3 [QTableWidget+xDelegate](https://forum.qt.io/topic/61705/tableview-with-different-cell-widgets) - 2015, editable, работает, но выглядит кривенько
- 3 [QTableView+QStandardItemModel+QStyledItemDelegate](https://discourse.techart.online/t/insert-a-widget-in-model-view-table-cell/12534/3) - 2020, hints
- 2 [etc](https://www.qtcentre.org/threads/44471-Inserting-a-Custom-Widget-inside-a-QTableView-Cell): 2012, hint

#### Итак:

1. &#9746; QTableView + QAbstractTableModel + QStyledItemDelegate + openPersistentEditor(idx) - феерическая хрень (delegate для edit прежде всего)
2. &#9744; QTableView.setIndexWidget()
3. &#9745; QTableWidget.setCellWidget():
  - hide table headers
  - Expand rows to content (set row size + resize inner) | content to row (layout?)
    + remove chart.axes
    + chart.setMargins(QMargins(0, 0, 0, 0))  # def 4x20
    + chart.layout().setContentsMargins(0, 0, 0, 0)  # def 4x6.0
