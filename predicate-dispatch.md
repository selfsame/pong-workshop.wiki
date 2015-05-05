```clj
(check divide [a b] {b neg?} false)

(rule divide [a b] {a number? b number?}
 (/ a b))

(rule divide [a b] {a vector? b vector?}
  (mapv / a b))

(before update [it]
 {it (has :pos :velcity)}
   (swap! (:pos it) (v+ % @(:vel it))))

(rule update [it] 
 {it (non :paused)}
 (draw it))

(rule draw [it]
 {it (has :pos :size :color)}
 (let [{:keys [pos size color]} it
       [x y] pos
       [w h] size]
 (render/box @(:pos it) @(:size it) color))
```