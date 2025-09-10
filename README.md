const express = require('express');
const http = require('http');
const socketIo = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = socketIo(server);

app.use(express.static(__dirname));

const rooms = {};

io.on('connection', (socket) => {
    socket.on('joinRoom', ({ roomId, playerName }) => {
        if (!rooms[roomId]) {
            rooms[roomId] = { players: [], responses: [] };
        }
        if (rooms[roomId].players.length >= 2) {
            socket.emit('error', 'Кімната заповнена!');
            return;
        }
        rooms[roomId].players.push(playerName);
        socket.join(roomId);
        socket.playerName = playerName;
        socket.roomId = roomId;
        io.to(roomId).emit('roomJoined', { roomId, players: rooms[roomId].players });
    });

    socket.on('submitResponse', ({ roomId, playerName, response, round }) => {
        rooms[roomId].responses.push({ playerName, response, round });
        io.to(roomId).emit('responseSubmitted', { playerName, response, round });
    });

    socket.on('restartGame', ({ roomId }) => {
        rooms[roomId].responses = [];
        io.to(roomId).emit('roomJoined', { roomId, players: rooms[roomId].players });
    });

    socket.on('disconnect', () => {
        if (socket.roomId && rooms[socket.roomId]) {
            rooms[socket.roomId].players = rooms[socket.roomId].players.filter(p => p !== socket.playerName);
            if (rooms[socket.roomId].players.length === 0) {
                delete rooms[socket.roomId];
            } else {
                io.to(socket.roomId).emit('error', `${socket.playerName} покинув гру!`);
            }
        }
    });
});

server.listen(process.env.PORT || 3000, () => {
    console.log('Сервер запущено');
});# i-dont-want-game
