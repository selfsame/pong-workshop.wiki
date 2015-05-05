```clj
(ns pong.core
  (:use-macros [pong.macros :only [el c e]])
    (:require 
    [clojure.browser.event :as event] 
    [pong.util :as util]
    [clojure.string :as string])) 

(enable-console-print!)

(defn animation-frame [f] (.requestAnimationFrame js/window f))
(defn append-child [el node] (.appendChild el node))

(defn fill-style [ctx color] (aset ctx "fillStyle" color))
(defn fill-rect [ctx x y w h] (.fillRect ctx x y w h))
(defn clear-rect [ctx x y w h] (.clearRect ctx x y w h))
(def canvas 
  (append-child (.-body js/document)
  (el canvas {:width 640 
              :height 480 
              :style "border:1px solid black;"})))

(def context (.getContext canvas "2d"))

(def BALL (atom [320 240 10 10]))
(def PING (atom [5 240 14 60]))
(def PONG (atom [615 240 14 60]))
(def SCORE (atom [0 0]))
(def VEL (atom [(rand-nth [-2 2]) (rand)]))
(def KEYS (atom #{}))

(event/listen (.-body js/document) "keydown" #(swap! KEYS conj (.-keyCode %)))
(event/listen (.-body js/document) "keyup" #(swap! KEYS disj (.-keyCode %)))

(defn reset-ball []
  (reset! VEL [(rand-nth [-4 4]) (rand)])
  (reset! BALL [320 240 10 10]))

(defn hit-paddle? [ball paddle]
  (let [[x y w h] @ball
        [px py pw ph] @paddle
        [hw hh] (mapv * [pw ph] [0.5 0.5])]
    (if (< (- px hw) (+ x 5) (+ px hw))
      (if (< (- py hh) (+ y 5) (+ py hh)) true))))

(defn update-ball [[x y w h]]
  ;check goal scoring
  (when (< x 0) 
    (swap! SCORE update-in [1] inc)
    (reset-ball))
  (when (< 645 x) 
    (swap! SCORE update-in [0] inc)
    (reset-ball))
  ;bounce on top and bottom
  (if (or (< y 0)(< 480 y)) 
    (swap! VEL update-in [1] -))
  ;bounce on paddle intersection
  (if (or (hit-paddle? BALL PING)
          (hit-paddle? BALL PONG))
    (swap! VEL update-in [0] -))

  (swap! BALL util/v+ @VEL))

(defn check-input [player up down]
  (if-let [n (cond (@KEYS up) -2  (@KEYS down) 2)]
    (swap! player update-in [1] #(+ % n))))

(defn game []
  (aset context "fillStyle" "rgba(0,0,0,0.1)")
  (fill-rect context 0 0 640 480)
  (update-ball @BALL)
  (check-input PING 87 83)
  (check-input PONG 38 40)    
  ;draw-things
  (aset context "fillStyle" "white")
  (mapv
    (fn [e]
      (let [[x y w h] @e]
        (fill-rect context  x y w h)))
    [BALL PING PONG])
  (animation-frame game))

(game)
```