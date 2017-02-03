**.tmux.conf**
```
set -g prefix C-a
unbind C-b

set -s escape-time 1

bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R

bind -r C-h select-window -t :-
bind -r C-h select-window -t :-

setw -g mode-keys vi

unbind p
bind p paste-buffer
bind -t vi-copy 'v' begin-selection
bind -t vi-copy 'y' copy-selection

set-window-option -g aggressive-resize
```

**my_tmux.sh**
```
tmux new-session -s right_my_mac_mini -d
tmux split-window -v -t right_my_mac_mini
tmux split-window -v -t right_my_mac_mini
tmux select-layout even-vertical

tmux send-keys -t right_my_mac_mini:0.0 'cd ~/workspace' C-m
tmux send-keys -t right_my_mac_mini:0.1 'cd ~/workspace' C-m
tmux send-keys -t right_my_mac_mini:0.2 'cd ~/workspace' C-m

tmux new-session -t right_my_mac_mini -s left_my_mac_mini -d

tmux new-window -t left_my_mac_mini
tmux split-window -v -t left_my_mac_mini
tmux select-layout even-vertical

tmux send-keys -t left_my_mac_mini:1.0 'cd ~/workspace' C-m
tmux send-keys -t left_my_mac_mini:1.1 'cd ~/workspace' C-m

#tmux attach -t my_mac_mini
```

**node1_tmux.sh**
```
tmux new-session -s right_node1 -d
tmux split-window -v -t right_node1
tmux split-window -v -t right_node1
tmux select-layout even-vertical

tmux send-keys -t right_node1:0.0 'ssh root@right_node1' C-m
tmux send-keys -t right_node1:0.1 'ssh root@right_node1' C-m
tmux send-keys -t right_node1:0.2 'ssh root@right_node1' C-m

tmux new-session -t right_node1 -s left_node1 -d

tmux new-window -t left_node1
tmux split-window -v -t left_node1
tmux select-layout even-vertical

tmux send-keys -t left_node1:1.0 'ssh root@right_node1' C-m
tmux send-keys -t left_node1:1.1 'ssh root@right_node1' C-m

#tmux attach -t right_node1
```