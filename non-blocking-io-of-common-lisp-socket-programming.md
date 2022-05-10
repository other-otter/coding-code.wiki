## install common-lisp compiler
```bash
# apt install sbcl or dnf install sbcl

# sbcl
```
## open two terminal in common-lisp
```common-lisp
;server-side
(declaim (sb-ext:muffle-conditions cl:warning))
(setf sb-impl::*default-external-format* :UTF-8)
(require :sb-bsd-sockets)

(setf side-string "here is server side")

```
```common-lisp
;client-side
(declaim (sb-ext:muffle-conditions cl:warning))
(setf sb-impl::*default-external-format* :UTF-8)
(require :sb-bsd-sockets)

(setf side-string "here is client side")

```
## make and use server socket
```common-lisp
;server-side
(setf address-string "127.0.0.1" port-string "8080")

(setf server-socket 
    (make-instance 'sb-bsd-sockets:inet-socket 
        :type     :stream 
        :protocol :tcp))

(setf
    server-address (sb-bsd-sockets:make-inet-address address-string)
    server-port (parse-integer port-string :junk-allowed t))

(setf (sb-bsd-sockets:sockopt-reuse-address server-socket) t)
(setf (sb-bsd-sockets:sockopt-keep-alive    server-socket) t)

(sb-bsd-sockets:socket-bind server-socket server-address server-port)

(sb-bsd-sockets:socket-listen server-socket 5)

(setf client-connection (sb-bsd-sockets:socket-accept server-socket)) ;blocking

(setf client-stream 
    (sb-bsd-sockets:socket-make-stream client-connection
        :input        t 
        :output       t 
        :auto-close   t
        :buffering    :full 
        :element-type '(unsigned-byte 8)))

(print side-string)
```
## connect and send message to server
```common-lisp
;client-side
(setf address-string "127.0.0.1" port-string "8080")

(setf client-socket 
    (make-instance 'sb-bsd-sockets:inet-socket 
        :type     :stream 
        :protocol :tcp))

(setf
    client-address (sb-bsd-sockets:make-inet-address address-string)
    client-port (parse-integer port-string :junk-allowed t))

(setf 
    user-connection (sb-bsd-sockets:socket-connect client-socket client-address client-port)
    user-stream (sb-bsd-sockets:socket-make-stream user-connection
        :input        t 
        :output       t 
        :auto-close   t
        :buffering    :full 
        :element-type '(unsigned-byte 8)))

(setf 
    client-message "common-lisp is easiest programming language"
    message-octets (sb-ext:string-to-octets client-message))

(write-sequence message-octets user-stream)

(finish-output user-stream)

(print side-string)
```
## use buffer to read from stream
```common-lisp
;server-side
(progn
    (setf read-buffer  (make-array (* 100 1024) :element-type '(unsigned-byte 8)))
    (setf read-buffer-length (length read-buffer)))

(defun read-from-stream (socket-stream)
    (let* ( (message-length 0) 
            (stream-eof nil)
            (socket-message (block k 
                (map-into 
                    read-buffer
                    (lambda () 
                        (unless (handler-case (listen socket-stream) (error () (setq stream-eof t) nil)) 
                            (let ((back-message 
                                    (if (= message-length read-buffer-length) 
                                        read-buffer 
                                        (subseq read-buffer 0 message-length)))) 
                                (return-from k back-message)))
                        (let ((the-byte (read-byte socket-stream nil :eof)))
                            (if (eq the-byte :eof)
                                (let ((back-message 
                                        (if (= message-length read-buffer-length) 
                                            read-buffer 
                                            (subseq read-buffer 0 message-length))))
                                    (setq stream-eof t) 
                                    (return-from k back-message))
                                (progn 
                                    (setq message-length (1+ message-length))
                                    the-byte))))))))
            (if stream-eof
                (progn
                    (print "eof in socket stream")
                    (finish-output))
                (if (zerop message-length)
                    (progn
                        (print "no message in socket stream")
                        (finish-output))
                    (handle-message socket-stream socket-message)))))
                    
(defun handle-message (stream message)
    (format t "~%stream:~A~%message:~A~%" stream (map 'string #'code-char message))
    (finish-output))

(read-from-stream client-stream)

(print side-string)

;(close client-stream)

;; https://other-otter.app/
```
