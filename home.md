## 我对这个小游戏的感悟
用了几天的时间，借鉴了下别人的代码做出来的2048，虽然大部分是借鉴人家的代码，但是写出来的时候成就感还是很强的，
并且也第一次接触到了MVC程序设计模式，我个人认为大概的方式就是：先设计好视图，再建立起基本的模型，
最后的再加入控制器调试。最关键的内容还是瓦片的合并算法以及类的设计。  
  
> 效果如下：   
![](https://github.com/LiuJiawei4132/2048/blob/master/photo/2048%E6%95%88%E6%9E%9C%E5%9B%BE-2.JPG)
## 需要使用到的类
* javax.swing.  
     + JFrame 窗口
     + JLable 标签
     + JPanel 面板
* java.awt.event.
     + KeyEvent 键盘监听事件号
     + KeyListener 键盘监听
* java.util.
     + ArrayList 根据下标遍历、访问元素效率较高，但增删效率较慢
     + List 
     + Random 获取随机数
# 第一步完成的功能：写一个界面
* 主函数
```java
public class GameMain {
    public static void main(String[] args) {
        Window window = new Window();
        window.initView();
        window.setTitle("D2048"); // 设置标题
        window.getContentPane().setPreferredSize(new Dimension(400, 500)); //对JFrame添加组件的一种方式
        //JFrame直接调用setBackground设置背景色不生效
        window.getContentPane().setBackground(new Color(0xfaf8ef)); // 设置背景颜色
        window.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);  // 退出程序
        window.setResizable(false); //去掉最大化按钮
        window.pack();    //获得最佳大小
        window.setVisible(true);    // 设置可见
    }
}
```
* 接下来要思考需要用到的变量
```java
class Window extends JFrame {
    private static int score = 0; // 分数
    final Font[] fonts = {new Font("", Font.BOLD, 48)
            , new Font("", Font.BOLD, 42)
            , new Font("", Font.BOLD, 36)
            , new Font("", Font.BOLD, 30)
            , new Font("", Font.BOLD, 24)
    };
    private GameBoard gameBoard;
    private JLabel ltitle;
    private JLabel lsctip;
    private JLabel lgatip;
    private JLabel lscore;
}
```
* 配置并添加组件至Windows面板
```java
public void initView() {
        ltitle = new JLabel("2048", JLabel.CENTER); // 建立一个JLabel标签
        ltitle.setFont(new Font("", Font.BOLD, 50)); // 设置字体
        ltitle.setForeground(new Color(0x776e65)); // 设置前景颜色
        ltitle.setBounds(0, 0, 120, 60); // 设置大小和位置
    
        lgatip = new JLabel("按方向键可以控制方块的移动，按ESC键可以重新开始游戏.", JLabel.CENTER);
        lgatip.setFont(new Font("", Font.ITALIC, 13));
        lgatip.setForeground(new Color(0x776e65));
        lgatip.setBounds(10, 75, 340, 15);
    
        lsctip = new JLabel("SCORE", JLabel.CENTER); // 建立一个JLabel标签
        lsctip.setFont(new Font("", Font.BOLD, 18)); // 设置字体
        lsctip.setForeground(new Color(0xeee4da)); // 设置前景颜色
        lsctip.setOpaque(true);                    // 设置透明度
        lsctip.setBackground(new Color(0xbbada0)); // 设置背景颜色
        lsctip.setBounds(290, 5, 100, 25);       // 设置背景大小以及位置
    
        lscore = new JLabel("0", JLabel.CENTER);
        lscore.setFont(new Font("", Font.BOLD, 25));
        lscore.setForeground(Color.WHITE);
        lscore.setOpaque(true);
        lscore.setBackground(new Color(0xbbada0));
        lscore.setBounds(290, 30, 100, 25);
    
        gameBoard = new GameBoard(); // 
        gameBoard.setPreferredSize(new Dimension(400, 400)); // 设置一个大小动态的窗口
        gameBoard.setBackground(new Color(0xbbada0));
        gameBoard.setBounds(0, 100, 400, 400); // 主要游戏面板为400×400
        gameBoard.setFocusable(true); // 设置控件为可获取焦点状态，只能设置成true才能获取事件
    
        this.add(ltitle);
        this.add(lsctip);
        this.add(lgatip);
        this.add(lscore);
        this.add(gameBoard);
}
```
> 效果如下:   
![效果图-1](https://github.com/LiuJiawei4132/2048/blob/master/photo/2048-1.png)  
* 接下来就要考虑Tile的类该怎么写了
先想好Tile所具有的属性，例如每个Tile的数值、Tile是否已经合成了、Tile该如何初始化？ 
```java
    class Tile {
        public int value; // 记录瓦片的值
        public boolean isMerge; // 判断是否为合成瓦片

        public Tile() {
            clearData();
        }

        public void clearData() { // 初始化瓦片
            this.value = 0;
            this.isMerge = false;
        }
    }
```
考虑到每个瓦片对应的数值不同，字体大小以及背景颜色都不同，所以我们要给写个获取颜色和大小的方法
```java
        public Font getFont() { // 获取字体大小
            int index = value < 100 ? 1 : value < 1000 ? 2 : value < 10000 ? 3 : 4;
            return fonts[index];
        }
        public Color getForeground() {  // 设置字体
            switch (value) {
                case 0:
                    // 颜色与瓦块背景色相同，因为每个瓦片初始值都为0，所以这时的字体颜色应与背景颜色一样
                    return new Color(0xcdc1b4); 
                case 2:
                case 4:
                    return new Color(0x776e65);
                default:
                    return new Color(0xf9f6f2);
            }
        }

        public Color getBackground() {
            switch (value) {
                case 0:
                    return new Color(0xcdc1b4);
                case 2:
                    return new Color(0xeee4da);
                case 4:
                    return new Color(0xede0c8);
                case 8:
                    return new Color(0xf2b179);
                case 16:
                    return new Color(0xf59563);
                case 32:
                    return new Color(0xf67c5f);
                case 64:
                    return new Color(0xf65e3b);
                case 128:
                    return new Color(0xedcf72);
                case 256:
                    return new Color(0xedcc61);
                case 512:
                    return new Color(0xedc850);
                case 1024:
                    return new Color(0xedc53f);
                case 2048:
                    return new Color(0xedc22e);
                case 4096:
                    return new Color(0x65da92);
                case 8192:
                    return new Color(0x5abc65);
                case 16384:
                    return new Color(0x248c51);
                default:
                    return new Color(0x248c51);
            }
        }
```
* 接下来我们就要给瓦片画个背景啦
```java
    class GameBoard extends JPanel {
        private static final int GAP_TILE = 16; // 4×80 = 320 间隙大小为 (400 - 320)/5 = 16
        private static final int ARC_TILE = 16; //瓦片圆角弧度
        private static final int SIZE_TILE = 80;//瓦片的大小 

        @Override
        public void paint(Graphics g) { 
            super.paint(g); // 覆写paint方法一定要先执行super.paint(g);
            for (int i = 0; i < 4; i++) {
                for (int j = 0; j < 4; j++) {
                    drawTile(g, i, j); 绘制4×4瓦片
                }
            }
        }
        public void drawTile(Graphics gg, int i, int j) {
            Graphics2D g = (Graphics2D)gg; // 向下转型成更强的画笔
            g.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                    RenderingHints.VALUE_ANTIALIAS_ON); // 为画笔加上抗锯齿特效
            g.setRenderingHint(RenderingHints.KEY_STROKE_CONTROL,
                    RenderingHints.VALUE_STROKE_NORMALIZE); // 笔划规范化控制提示值——几何形状应当规范化
            Tile tile = tiles[i][j];
            // 瓦片背景色
            g.setColor(tile.getBackground()); 
            // 绘制圆角矩形
            //fillRoundRect(int x, int y, int width, int height, int arcWidth, int arcHeight);
            g.fillRoundRect(GAP_TILE + (GAP_TILE + SIZE_TILE) * j // 位置 = 间距 + (瓦片大小 + 间距 * 位置) 
                        , GAP_TILE + (GAP_TILE + SIZE_TILE) * i
                        , SIZE_TILE, SIZE_TILE, ARC_TILE, ARC_TILE);
            // 字体颜色
            g.setColor(tile.getForeground());
            Font font = tile.getFont();
            g.setFont(font);
            FontMetrics fms = getFontMetrics(font);
            String value = String.valueOf(tile.value); // 将int转化成String
            g.drawString(value, GAP_TILE + (GAP_TILE + SIZE_TILE) * j 
                    + (SIZE_TILE - fms.stringWidth(value)) / 2 // 数值横坐标位置 = 瓦片位置 + (瓦片大小 + 字体长度) / 2
                    ,GAP_TILE + (GAP_TILE + SIZE_TILE) * i
                    + (SIZE_TILE - fms.getAscent() - fms.getDescent()) / 2
                    + fms.getAscent());
        }
    }
```
> 效果如下  
![2048-3](https://github.com/LiuJiawei4132/2048/blob/master/photo/%E6%95%88%E6%9E%9C%E5%9B%BE-3.JPG)
```

# Model（模型）
* 按下方向键时的合并算法
