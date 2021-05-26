Let's create a generic class:
`var Person = new Class(function() {
    // properties:
    this.chromosome = "XX|XY";
    var _planet = "Earth";
    
    // methods:
    this.init = function() {
        this.status = "alive";
    };
    this.getSex = function() {
        if (this.chromosome === "XX") {
            return "Female";
        } else if (this.chromosome === "XY") {
            return "Male";
        }
    };
    this.getPlanet = function() {
        return _planet;
    };
});`

