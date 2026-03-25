canvas.addEventListener('mousemove', (e) => {
    if (selectedSticker >= 0) {
        const rect = canvas.getBoundingClientRect();
        const x = e.clientX - rect.left;
        const y = e.clientY - rect.top;
        stickers[selectedSticker].x = x;
        stickers[selectedSticker].y = y;
        
        // ROTATION: Hold Shift to rotate!
        if (e.shiftKey) {
            const centerX = canvas.width / 2;
            const centerY = canvas.height / 2;
            const dx = x - centerX;
            const dy = y - centerY;
            stickers[selectedSticker].rotation += 5; // Rotate 5°
        }
        draw();
    }
}); Nxt
