```clj
(ns pong.compentity
  (:use-macros [pong.macros :only [c e]])) 

(C :tag [k]
  (init [c] (_register k (e c)))
  (destroy [c] (_unregister k (e c))))

(C :children [col]
  (init [c] (mapv init col))
  (destroy [c] (mapv destroy col))
  (update [c] (mapv update col)))

(C :display [node]
  (init [c]
   (mount {:rect [0 0 (.-width node) (.-height node)]}))
  (update [c] 
   (reset! _CTX (.getContext node "2d"))))

(C :rect [x y w h]
  (update [c]
   (draw/box x y w h (:or (:color (e c)) "red"))))

(C :velocity [x y]
  (update [c]
   (when-let [r (:rect (e c))]
    (set! (.x r) (+ (.x r) x))
    (set! (.y r) (+ (.y r) y)))))

(C :player [up down]
  (update [c]
   (when-let [r (:rect (e c))]
    (route key-down? 
     up   (set! (.x r) (+ (.x r) -1))
     down (set! (.x r) (+ (.x r)  1))))))


(def main
  (E :tag :root
     :display canvas
     :children 
     [[(E :tag :ball
         :rect [320 240 10 10]
         :color "red"
         :velocity [(rand-nth [-2 2]) (- (rand) 0.5)])
      (E :tag :ping
         :rect [10 240 10 30]
         :color "#bada55"
         :velocity [0 0]
         :player [87 83]) 
      (E :tag :pong
         :rect [10 240 10 30]
         :color "#bada55"
         :velocity [0 0]
         :player [87 83]) ]]))

(pump main)
```