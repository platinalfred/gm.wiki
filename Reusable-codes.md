## Knockout/Jquery Code for filtering the districts, counties, subcounties, parishes

     var ViewModel = function() {
		var self = this;
		self.districtsList = ko.observableArray(<?php echo json_encode($districts);?>);	
		self.countiesList = ko.observableArray(<?php echo json_encode($counties);?>);	
		self.scountiesList = ko.observableArray(<?php echo json_encode($scounties);?>);	
		self.parishesList = ko.observableArray(<?php echo json_encode($parishes);?>);

		//useful variables for the form
		self.district = ko.observable();
		self.county = ko.observable();
		self.scounty = ko.observable();
		self.parish = ko.observable();
		
		self.filteredCountiesList = ko.computed(function() {
			if(self.district()){
				return ko.utils.arrayFilter(self.countiesList(), function(county) {
					return (parseInt(self.district().id)==parseInt(county.fk_district_id));
				});
			}
		});	
		self.filteredSCountiesList = ko.computed(function() {
			if(self.county()){
				return ko.utils.arrayFilter(self.scountiesList(), function(scounty) {
					return (parseInt(self.county().id)==parseInt(scounty.fk_county_id));
				});
			}
		});	
		self.filteredParishesList = ko.computed(function() {
			if(self.scounty()){
				return ko.utils.arrayFilter(self.parishesList(), function(parish) {
					return (parseInt(self.scounty().id)==parseInt(parish.fk_subcounty_id));
				});
			}
		});
		
		//set options value afterwards
		self.setOptionValue = function(propId) {
			return function (option, item) {
				if (item === undefined) {
					option.value = "";
				} else {
					option.value = item[propId];
				}
			}
		};	
      }

Application of the variables to the select elements
 
     data-bind='options: districtsList, optionsText: "district_name", optionsCaption: "Select distict...", optionsAfterRender: setOptionValue("id"), value: district'
     data-bind='options: filteredCountiesList, optionsText: "county_name", optionsCaption: "Select county...", optionsAfterRender: setOptionValue("id"), value: county'
     data-bind='options: filteredSCountiesList, optionsText: "subcounty_name", optionsCaption: "Select subcounty...", optionsAfterRender: setOptionValue("id"), value: scounty'
     data-bind='options: filteredParishesList, optionsText: "parish_name", optionsCaption: "Select parish...", optionsAfterRender: setOptionValue("id"), value: parish'

## Knockout Code to delete a displayed object via HTML
Below code is the html markup together with the KO data-binds

`<a href='#' data-bind="confirmClick: { message: 'Are you sure?', click: $root.removePhoto }" class="pull-right" title="Delete this photo">`

** Note the confirmClick databind, that has been defined below **

`ko.bindingHandlers.confirmClick = {
    init: function(element, valueAccessor, allBindings, viewModel) {
        var value = valueAccessor();
        var message = ko.unwrap(value.message);
        var click = value.click;
        ko.applyBindingsToNode(element, { click: function () {
            if (confirm(message))
                return click.apply(this, Array.prototype.slice.apply(arguments));
        }}, viewModel);
    }
}`

**And the removePhoto function (which may be within your viewmodel declaration)**

`self.removePhoto = function(class_photo) {
		//first delete from the server, if successful, then delete from the local copy of the array
		$.ajax({
			url:'<?php echo site_url("training/del_photo");?>',
			type:'post',
			data:{id:class_photo.id},
			dataType:'json',
			success:function(result){
				if( result.success )
					self.classPhotos.remove(class_photo); //this is your items list array
				else
					alert("Photo could not be deleted");
			}			
		});
	};`