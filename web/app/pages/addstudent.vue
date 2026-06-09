<template>
    <v-app> 
        <v-main>
            <v-container>
                <v-row>
                    <v-col>
                        <v-text-field
                            label="Student No."
                            variant="outlined"
                        ></v-text-field>
                    </v-col>

                    <v-col
                        cols="12"
                        md="4">
                        <v-text-field
                            label="Last Name"
                            variant="outlined"
                            placeholder="Dela Cruz"
                            clearable
                        ></v-text-field>
                    </v-col>

                    <v-col
                        cols="12"
                        md="4">
                        <v-text-field
                            label="First Name"
                            variant="outlined"
                            placeholder="Juan"
                            clearable
                        ></v-text-field>
                    </v-col>

                    <v-col
                        cols="12"
                        md="4">
                        <v-text-field
                            label="Middle Name"
                            variant="outlined"
                            placeholder="Santos"
                            clearable
                        ></v-text-field>
                    </v-col>

                    <v-col
                        cols="12"
                        md="4"
                    >
                        <v-combobox
                            label="Course"
                            variant="outlined"
                            placeholder="Please choose"
                            clearable
                            :items="['BSCS','DCT']"
                        ></v-combobox>
                    </v-col>

                    <v-col
                        cols="12"
                        md="4"
                    >
                        <v-combobox
                            label="Year"
                            variant="outlined"
                            placeholder="Please choose"
                            clearable
                            :items="['1st','2nd','3rd','4th']"
                        ></v-combobox>
                    </v-col>

                    <v-col
                        cols="12"
                        md="4"
                    >
                         <v-combobox
                            label="Section"
                            variant="outlined"
                            placeholder="Please choose"
                            clearable
                            :items="['A','B','C','D']"
                        ></v-combobox>
                    </v-col>

                    <v-col
                        cols="12"
                        md="4"
                    >
                        <v-text-field
                            label="Address"
                            variant="outlined"
                            clearable
                        ></v-text-field>
                    </v-col>

                    <v-col
                        cols="12"
                        md="4"
                    >
                        <v-text-field
                            label="Contact No."
                            variant="outlined"
                            placeholder="09xxxxxxxxx"
                            clearable
                        ></v-text-field>
                    </v-col>

                    <v-col
                        cols="12"
                        md="4"
                    >
                        <v-combobox
                            chips
                            label="Gender"
                            variant="outlined"
                            placeholder="Please choose"
                            :items="['Female','Male','LGBTQ']"
                        ></v-combobox>
                    </v-col>
                </v-row>

                <!-- <v-btn
                    prepend-icon="mdi-content-save"
                    variant="outlined"
                    color="blue">
                    Save
                </v-btn> -->
            </v-container>
        </v-main>
    </v-app>
</template>