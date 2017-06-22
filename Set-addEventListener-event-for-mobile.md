      function _getStartEvent() {
        // Set the correct event based on userAgent.
        var startEvent = 'click';
        if (navigator.userAgent.match(/iPhone/i) ||
          navigator.userAgent.match(/iPad/i) ||
          navigator.userAgent.match(/Android/i)) {
          startEvent = 'touchend';
        }
        return startEvent;
      }