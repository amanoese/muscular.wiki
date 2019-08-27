Welcome to the muscular wiki!

## 便利なコマンド

### 全員表示したいとき
```bash 
$ muscular pose -l | grep -P '\p{Katakana}' | xargs -L1 -I@ muscular shout -p @ @
```