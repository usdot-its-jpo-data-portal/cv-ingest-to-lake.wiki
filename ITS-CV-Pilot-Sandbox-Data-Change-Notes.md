<ul>
                            	<li>
                            		<p><strong>2019-08-26</strong>: Reorganization of the the Wyoming data folders to be based on <code>generatedAt</code> timestamp instead of <code>receivedAt</code> timestamp is now complete. All data in the <code>wydot</code> and <code>thea</code> subfolders are now organized by <code>generatedAt</code> timestamp. Wyoming data up until end of July 2019 that is organized based on <code>receivedAt</code> timestamp will be available in the <code>wydot_backup</code> folder until January 1, 2020. If you have any concerns about the reorganization of ITS Sandbox data, please contact <a href="mailto:data.itsjpo@dot.gov">data.itsjpo@dot.gov</a>.</p>
                            	</li>
                                <li>
                                    <p><strong>2019-07-19</strong>: This is an update regarding errors in the Wyoming metadata that was communicated to the user community on 3/8/2019 and 4/26/2019.</p>
                                    <p>Restoration of the historical data is completed as of 6/28/2019. Furthermore, we will be reorganizing the Wyoming data folders to be based on <code>generatedAt</code> timestamp instead of <code>receivedAt</code> timestamp in the coming weeks to ensure easier retrieval of relevant data. To stay abreast of future issues regarding Wyoming Connected Vehicle Pilot data, we suggest that you monitor the open issues of the JPO Operational Data Environment repository at <a href="https://github.com/usdot-jpo-ode/jpo-ode" target="_blank" rel="noopener noreferrer">https://github.com/usdot-jpo-ode/jpo-ode</a>.</p>
                                    <p>We appreciate your patience over the last few months as we resolved these errors. If you have any question about these issues, concerns about the reorganization of ITS Sandbox data, or additional data issues to report, please contact <a href="mailto:data.itsjpo@dot.gov">data.itsjpo@dot.gov</a>.</p>
                                </li>
                                <li>
                                    <p><strong>2019-04-26</strong>: This is an update regarding errors in the Wyoming metadata that was communicated to the user community on 3/8/2019.The bug manifested itself in incorrect metadata fields in the Wyoming Basic Safety Message (BSM) data. All <strong>payload</strong> data included in BSM are <strong>unaffected and entirely correct.</strong></p>
                                    <p>The ODE software version that contributed to the Metadata field errors has been corrected and deployed to Wyoming production server on 4/11/2019. No more invalid data is being deposited to DataHub as of 4/12/2019. All existing invalid data have also been removed. The historical data will be restored in the upcoming days and weeks. A final communication will be made once all data restoration has been completed.</p>
                                    <p>We appreciate your patience as we work through resolving these metadata errors and if you have any question about these issues, please feel free to contact <a href="mailto:data.itsjpo@dot.gov">data.itsjpo@dot.gov</a>.</p>
                                </li>
                                <li>
                                    <p><strong>2019-03-08</strong>: We would like to bring to your attention some errors in the <strong>Wyoming BSM</strong> <span style="text-decoration: underline;">metadata</span> fields described below:</p>
                                    <table class="table table-bordered table-hover table-striped dataTable no-footer" style="width: auto;">
                                        <thead>
                                            <tr>
                                                <th>Data Type</th>
                                                <th>Inconsistency Observed</th>
                                                <th>Deposit Time Frame</th>
                                            </tr>
                                        </thead>
                                        <tbody>
                                            <tr>
                                                <td>Basic Safety Messages (BSM)</td>
                                                <td>Erroneous metadata observed in the following fields:
                                                    <ul>
                                                        <li>metadata.bsmSource</li>
                                                        <li>metadata.securityResultCode</li>
                                                        <li>metadata.receivedMessageDetails</li>
                                                        <li>metadata.odeReceivedAt</li>
                                                        <li>metadata.recordGeneratedAt</li>
                                                    </ul>
                                                </td>
                                                <td>
                                                    12/3/2018 - 2/12/2019
                                                </td>
                                            </tr>
                                            <tr>
                                                <td>Basic Safety Messages (BSM)</td>
                                                <td>Missing metadata observed in the following field:
                                                    <ul>
                                                        <li>metadata.bsmSource</li>
                                                    </ul>
                                                </td>
                                                <td>2/13/2019 - <code style="color: #333">Present</code></td>
                                            </tr>
                                        </tbody>
                                    </table>
                                    <p>All <strong><em>payload</em></strong> data included in BSM are <strong>unaffected and entirely correct</strong>. <span style="text-decoration: underline;">We expect that these metadata errors be fully corrected in a few weeks and all invalid metadata be removed shortly after. </span></p>
                                    <p>We appreciate your patience as we work through these metadata errors and if you have any question about these issues, please feel free to contact <a href="mailto:data.itsjpo@dot.gov">data.itsjpo@dot.gov.</a></p>
                                </li>
                                <li><b>2018-12-18</b>: WYDOT TIM data schema version 6 has been released. Updated TIM dataset description can be found <a href="http://test-usdot-its-cvpilot-public-data.s3.amazonaws.com/wydot/TIM/readme.html" target="_blank" rel="noopener noreferrer">here</a>.</li>
                            </ul>