**dataTable**

***

The dataTable widget is a jquery plugin with a materialize style to allow build data grid components

With the features below:

self._headerOptions = {
                show: true,

                title: "Error en parámetro 'tipoBandeja'",

                showColumnsOption: true,

                showSearchOption: false,

                showRemoveFiltersOption: false
            };
            self._selectableRows = {
                show: true,
                multiSelect: false,
                allowSelectableAll: false
            };
            self._actionsRows = null;
            self._columnsDefinition = [];
            self._paginationOptions = {
                show: true,
                currentPage: 1,
                itemsByPage: [
                    { displayText: "5", value: 5, active: true },
                    { displayText: "10", value: 10, active: false },
                    { displayText: "20", value: 20, active: false }
                ]
            };
            self._data = {
                infoFieldName: "data.pageElements",
                totalItemsFieldName: "data.totalItems",
                info: null
            };

self._headerOptions.title = "En espera de profesional";
                    self._actionsRows = {
                        show: true,
                        actions: [
                            {
                                displayName: "Reasignar profesional",
                                handler: ['data.item', (item) => { return self.reasignarProfesional(item); }]
                            }
                        ]
                    };

                    self._columnsDefinition = [
                        {
                            name: "siniestro.fechaHoraReporte",
                            displayName: " Fecha de registro ",
                            format: "datetime|YYYY/MM/DD HH:mm:ss",
                            show: true,
                            columnFilter: { show: true, criteria: self._criteria }
                        },
                        {
                            name: "numeroTramite",
                            displayName: " NT ",
                            show: true,
                            columnFilter: { show: true, criteria: self._criteria }
                        },
                        {
                            name: "poliza",
                            displayName: " Póliza ",
                            show: true,
                            columnFilter: { show: true, criteria: self._criteria },
                            cellTemplate: ["data.item", (item) => {
                                return self.obtenerNumeroPolizaFromSiniestroDanio(item);
                            }]
                        },
                        {
                            name: "codigoFiliacion",
                            displayName: " Código filiación profesional ",
                            show: true,
                            columnFilter: { show: true, criteria: self._criteria },
                            cellTemplate: ["data.item", (item) => {
                                return self.obtenerCodigoFiliacionAjustadorDespachoFromSiniestroDanio(item);
                            }]
                        },
                        {
                            name: "siniestroProveedorCollection[0].helper_estandar",
                            displayName: " En espera profesional ",
                            show: true,
                            cellTemplate: ["data.item", (item) => {
                                return self.obtenerInidcadorEnEsperaDeProfesional(item);
                            }]
                        }
                    ];
                    self._data.info = ['pagination.itemsByPage', 'pagination.currentPage', 'option.search'
                        , 'filter.columns', 'filter.criteria', 'filter.values'
                        , (itemsByPage, currentPage, search, columns, criteria, values) => {
                            var parameters = {
                                tamanioPagina: itemsByPage,
                                numeroPagina: currentPage,
                                queryElement: search,
                                columnas: columns,
                                operadores: criteria,
                                valores: values
                            };
                            console.log(parameters);
                            return AccionesBandejaCabina.obtenerSiniestrosEnEsperaDeRespuestaDeProfesionalPaginado(parameters);
                        }];


dataTable({

                height: 200,
                headerOptions: self._headerOptions,
                loadingIndicator: true,
                selectableRows: self._selectableRows,
                actionsRows: self._actionsRows,
                columnsDefinition: self._columnsDefinition,
                rowsDefinition: { stripedTable: true },
                paginationOptions: self._paginationOptions,
                data: self._data
            });