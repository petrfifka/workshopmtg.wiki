function isObjectInArray(jsonArray, keyname, value) {
    return getObjectFromArray(jsonArray, keyname, value) !== null;
}

function objectToBeInArray(jsonArray, keyname, value) {
    pm.expect(isObjectInArray(jsonArray, keyname, value)).to.be.true;
}

//Find value in non object array
function getValueFromArray(jsonArray, value) {
    var arrayValue = null; 
        _.each(jsonArray, (arrayItem) => {
           if(_.get(keyname) === value) { 
               arrayValue = arrayItem;
           }
    });
    return arrayValue;
}

function getObjectFromArray(jsonArray, keyname, value) {
    var jsonObject = null;
        _.each(jsonArray, (arrayItem) => {
           if(_.get(arrayItem, keyname) === value) {
               jsonObject = arrayItem;
           }
    });
    return jsonObject;
}
