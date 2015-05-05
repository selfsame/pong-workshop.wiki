```clj

(check divide [a b] {b neg?} (prn "imagination error") nil)
(rule divide [a b] {a number? b number?} (/ a b))
(rule divide [a b] {a vector? b vector?} (mapv divide a b))

(after init [it] {it (has :children)}
  (mapv init @(:children it)))

(rule init [it] {it (has :canvas :size)}
  (let [[w h] @(:size it)]
    (reset! (:canvas it)
      (util.dom/append (util.dom/el "<canvas width='"w"' height='"h"></canvas>")))))

(def CTX (atom nil))

(rule update [it] {it (has :canvas)}
  (reset! CTX (.getContext @(:canvas it) "2d")))

(before update [it] {it (has :pos :velcity)}
   (swap! (:pos it) (v+ % @(:vel it))))

(after update [it] {it (has :renderer)} (draw-rect it))

(before draw-rect [it] {it (has :color)}
  (.fillStyle @CTX @(:color it)))

(rule draw-rect [it] {it (has :pos :size}
  (let [[x y] @(:pos it)
        [w h] @(:size it)]
  (.fillRect @CTX x y w h))





```