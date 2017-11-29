# Setup
1. install nodejs
```bash
sudo apt-get install nodejs
```
2. symbolically link nodejs to node
```bash
sudo ln -s /usr/bin/nodejs /usr/bin/node
```
3. install npm
```bash
sudo apt-get install npm
```
4. install karma
```bash
sudo npm install -g karma
```
5. install jasmine-core, karma-jasmine, karma-cli
```bash
sudo npm install -g jasmine-core, karma-jasmine, karma-cli
```
6. run karma init
```bash
karma init
```
7. Leave everything on default

# Testing
Jasmine is the testing framework of choice for most AngularJS developers. Its syntax is relatively straightforward. 

```
describe("Toaster", function() {
  var dubya;
  it("exists",function() {
    dubya = "probably";
    expect(dubya).ToBe("Probably")
  });
});
```

The describe function is where a collection of similar tests will go i.e. testing classes and large methods. "It" describes an individual test. The expect statement is where the expected result of the test is defined. 

## Angular JS
Testing Angular JS with Jasmine is all about the setup which is why it is handy to use the BeforeEach function of jasmine to prepare each test. 
```
beforeEach(inject(function(_$controller_,_$rootScope_,_$log_,_$location_,_$routeParams_,_$filter_,_$window_,_params_,_dataSrv_,_userSrv_,_EVENTS_) {
        $controller = _$controller_;
        $rootScope = _$rootScope_;
        $scope = $rootScope.$new;
        $log = _$log_;
        $location = _$location_;
        $routeParams = _$routeParams_;
        $filter = _$filter_;
        $window = _$window_;
        params = _params_;
        dataSrv = _dataSrv_;
        userSrv = _userSrv_;
        EVENTS = _EVENTS_;
        
        proposalCtrl = $controller('proposalCtrl', {
            $rootScope : _$rootScope_,
            $scope : $scope,
            $log : _$log_,
            $location : _$location_,
            $routeParams : _$routeParams_,
            $filter : _$filter_,
            $window : _$window_,
            params : _params_,
            dataSrv : _dataSrv_,
            userSrv : _userSrv_,
            EVENTS : _EVENTS_
        });
    }));
 ```
What's happening here is that the BeforeEach is calling a function that injects the variables into a controller function. The main issue is getting the proposalCtrl function inside of proposal.js to communicate with the test function and have it return the proper methods. Until we can solve this issue, unit-testing will remain on the back-burner for J-term and Spring semester inclusion.