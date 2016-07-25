'use strict';
//responsive?
//works with smart table?
//content is small - what happens?
//are the final number of items the same as the original? yes 271 === 271
function megaScroll($timeout, $q) {
  return {
    restrict: 'E',
    scope: {
      selector: '@',
      elemHeight: '@',
      viewportHSelector: '@',
      srcTable: '=',
      displayTable: '='
    },
    link: function($scope, element) {

      $timeout(function() {
        var table = element.find($scope.selector);
        var viewportHeight = $($scope.viewportHSelector).innerHeight();
        console.log(viewportHeight);
        var rowsPerPage = Math.round(viewportHeight / $scope.elemHeight);

        $q.when($scope.srcTable).then(function(response) {
          $scope.srcTable = response;
          $scope.displayTable = [].concat($scope.srcTable.slice(0, rowsPerPage));
          $scope.rowHead = rowsPerPage;

          $scope.head = table.scrollTop();
          table.on('scroll', function() {
            $timeout.cancel(scrollTimeout);
            var scrollTimeout = $timeout(function() {
              var contentHeight = $scope.displayTable.length * $scope.elemHeight;
              var contentEnd = contentHeight - viewportHeight < 0 ? 2 * $scope.elemHeight : contentHeight - viewportHeight;
              if ($scope.head < table.scrollTop()) {
                console.log('went down');
                if (table.scrollTop() + 10 * $scope.elemHeight > contentEnd) {
                  $scope.displayTable = $scope.displayTable.concat($scope.srcTable.slice($scope.rowHead, $scope.rowHead + rowsPerPage));
                  $scope.rowHead = $scope.rowHead + rowsPerPage;
                }
              } else if ($scope.head > table.scrollTop()) {
                console.log('went up');
              } else {}
              $scope.head = table.scrollTop();
              console.log('stopped scrolling');
            }, 250);

          });
        });

        console.log($scope);
      }, 0);

    }
  };
}

angular.module('insights.reinsurance.directives.megaScroll', [])
  .directive('mitMegaScroll', ['$timeout', '$q', megaScroll]);