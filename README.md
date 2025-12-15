# BlockDTTHGroup3
class Car {

    
    private String company_name;
    private String model_name;
    private int year;
    private double mileage;

    
    public Car(double mileage) {
        this.mileage = mileage;
    }

    
    public void setCompanyName(String companyName) {
        this.company_name = companyName;
    }

    public String getCompanyName() {
        return company_name;
    }

    
    public void setModelName(String modelName) {
        this.model_name = modelName;
    }

    public String getModelName() {
        return model_name;
    }

    
    public void setYear(int year) {
        if (year > 1885) { 
            this.year = year;
        } else {
            System.out.println("Invalid year!");
        }
    }

    public int getYear() {
        return year;
    }

    
    public double getMileage() {
        return mileage;
    }

    
    public int getCarAge(int currentYear) {
        return currentYear - year;
    }

    
    public String carCondition(int currentYear) {
        int age = getCarAge(currentYear);
        if (age <= 5) {
            return "New Car";
        } else if (age <= 10) {
            return "Moderately Used Car";
        } else {
            return "Old Car";
        }
    }

    
    public String mileageCategory() {
        if (mileage < 20000) {
            return "Low Mileage";
        } else if (mileage <= 100000) {
            return "Average Mileage";
        } else {
            return "High Mileage";
        }
    }

    
    public void displayCarInfo(int currentYear) {
        System.out.println("Company Name: " + company_name);
        System.out.println("Model Name: " + model_name);
        System.out.println("Year: " + year);
        System.out.println("Mileage: " + mileage + " km");
        System.out.println("Car Age: " + getCarAge(currentYear) + " years");
        System.out.println("Condition: " + carCondition(currentYear));
        System.out.println("Mileage Category: " + mileageCategory());
    }

    
    public static void main(String[] args) {

        Car car = new Car(45000);

        car.setCompanyName("Toyota");
        car.setModelName("Corolla");
        car.setYear(2019);

        car.displayCarInfo(2025);
    }
}
