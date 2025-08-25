<div class="section" id="univariate-features">
<h2>Univariate features<a class="headerlink" href="https://mne.tools/mne-features/api.html#univariate-features" title="Permalink to this headline"></a></h2>
<p>Functions</p>

get_univariate_funcs(sfreq) | Mapping between aliases and univariate feature functions.
-- | --
compute_mean(data) | Mean of the data (per channel).
compute_variance(data) | Variance of the data (per channel).
compute_std(data) | Standard deviation of the data.
compute_ptp_amp(data) | Peak-to-peak (PTP) amplitude of the data (per channel).
compute_skewness(data) | Skewness of the data (per channel).
compute_kurtosis(data) | Kurtosis of the data (per channel).
compute_rms(data) | Root-mean squared value of the data (per channel).
compute_quantile(data[, q]) | Quantile of the data (per channel).
compute_hurst_exp(data) | Hurst exponent of the data (per channel).
compute_app_entropy(data[, emb, metric]) | Approximate Entropy (AppEn, per channel).
compute_samp_entropy(data[, emb, metric]) | Sample Entropy (SampEn, per channel).
compute_decorr_time(sfreq, data) | Decorrelation time (per channel).
compute_pow_freq_bands(sfreq, data[, …]) | Power Spectrum (computed by frequency bands).
compute_hjorth_mobility_spect(sfreq, data[, …]) | Hjorth mobility (per channel).
compute_hjorth_complexity_spect(sfreq, data) | Hjorth complexity (per channel).
compute_hjorth_mobility(data) | Hjorth mobility (per channel).
compute_hjorth_complexity(data) | Hjorth complexity (per channel).
compute_higuchi_fd(data[, kmax]) | Higuchi Fractal Dimension (per channel).
compute_katz_fd(data) | Katz Fractal Dimension (per channel).
compute_zero_crossings(data[, threshold]) | Number of zero-crossings (per channel).
compute_line_length(data) | Line length (per channel).
compute_spect_slope(sfreq, data[, fmin, …]) | Linear regression of the the log-log frequency-curve (per channel).
compute_spect_entropy(sfreq, data[, …]) | Spectral Entropy (per channel).
compute_svd_entropy(data[, tau, emb]) | SVD entropy (per channel).
compute_svd_fisher_info(data[, tau, emb]) | SVD Fisher Information (per channel).
compute_energy_freq_bands(sfreq, data[, …]) | Band energy (per channel).
compute_spect_edge_freq(sfreq, data[, …]) | Spectal Edge Frequency (per channel).
compute_wavelet_coef_energy(data[, wavelet_name]) | Energy of Wavelet decomposition coefficients (per channel).
compute_teager_kaiser_energy(data[, …]) | Compute the Teager-Kaiser energy.

</div>Univariate features

Functions

[get_univariate_funcs](https://mne.tools/mne-features/generated/mne_features.univariate.get_univariate_funcs.html#mne_features.univariate.get_univariate_funcs)(sfreq)
	

Mapping between aliases and univariate feature functions.

[compute_mean](https://mne.tools/mne-features/generated/mne_features.univariate.compute_mean.html#mne_features.univariate.compute_mean)(data)
	

Mean of the data (per channel).

[compute_variance](https://mne.tools/mne-features/generated/mne_features.univariate.compute_variance.html#mne_features.univariate.compute_variance)(data)
	

Variance of the data (per channel).

[compute_std](https://mne.tools/mne-features/generated/mne_features.univariate.compute_std.html#mne_features.univariate.compute_std)(data)
	

Standard deviation of the data.

[compute_ptp_amp](https://mne.tools/mne-features/generated/mne_features.univariate.compute_ptp_amp.html#mne_features.univariate.compute_ptp_amp)(data)
	

Peak-to-peak (PTP) amplitude of the data (per channel).

[compute_skewness](https://mne.tools/mne-features/generated/mne_features.univariate.compute_skewness.html#mne_features.univariate.compute_skewness)(data)
	

Skewness of the data (per channel).

[compute_kurtosis](https://mne.tools/mne-features/generated/mne_features.univariate.compute_kurtosis.html#mne_features.univariate.compute_kurtosis)(data)
	

Kurtosis of the data (per channel).

[compute_rms](https://mne.tools/mne-features/generated/mne_features.univariate.compute_rms.html#mne_features.univariate.compute_rms)(data)
	

Root-mean squared value of the data (per channel).

[compute_quantile](https://mne.tools/mne-features/generated/mne_features.univariate.compute_quantile.html#mne_features.univariate.compute_quantile)(data[, q])
	

Quantile of the data (per channel).

[compute_hurst_exp](https://mne.tools/mne-features/generated/mne_features.univariate.compute_hurst_exp.html#mne_features.univariate.compute_hurst_exp)(data)
	

Hurst exponent of the data (per channel).

[compute_app_entropy](https://mne.tools/mne-features/generated/mne_features.univariate.compute_app_entropy.html#mne_features.univariate.compute_app_entropy)(data[, emb, metric])
	

Approximate Entropy (AppEn, per channel).

[compute_samp_entropy](https://mne.tools/mne-features/generated/mne_features.univariate.compute_samp_entropy.html#mne_features.univariate.compute_samp_entropy)(data[, emb, metric])
	

Sample Entropy (SampEn, per channel).

[compute_decorr_time](https://mne.tools/mne-features/generated/mne_features.univariate.compute_decorr_time.html#mne_features.univariate.compute_decorr_time)(sfreq, data)
	

Decorrelation time (per channel).

[compute_pow_freq_bands](https://mne.tools/mne-features/generated/mne_features.univariate.compute_pow_freq_bands.html#mne_features.univariate.compute_pow_freq_bands)(sfreq, data[, …])
	

Power Spectrum (computed by frequency bands).

[compute_hjorth_mobility_spect](https://mne.tools/mne-features/generated/mne_features.univariate.compute_hjorth_mobility_spect.html#mne_features.univariate.compute_hjorth_mobility_spect)(sfreq, data[, …])
	

Hjorth mobility (per channel).

[compute_hjorth_complexity_spect](https://mne.tools/mne-features/generated/mne_features.univariate.compute_hjorth_complexity_spect.html#mne_features.univariate.compute_hjorth_complexity_spect)(sfreq, data)
	

Hjorth complexity (per channel).

[compute_hjorth_mobility](https://mne.tools/mne-features/generated/mne_features.univariate.compute_hjorth_mobility.html#mne_features.univariate.compute_hjorth_mobility)(data)
	

Hjorth mobility (per channel).

[compute_hjorth_complexity](https://mne.tools/mne-features/generated/mne_features.univariate.compute_hjorth_complexity.html#mne_features.univariate.compute_hjorth_complexity)(data)
	

Hjorth complexity (per channel).

[compute_higuchi_fd](https://mne.tools/mne-features/generated/mne_features.univariate.compute_higuchi_fd.html#mne_features.univariate.compute_higuchi_fd)(data[, kmax])
	

Higuchi Fractal Dimension (per channel).

[compute_katz_fd](https://mne.tools/mne-features/generated/mne_features.univariate.compute_katz_fd.html#mne_features.univariate.compute_katz_fd)(data)
	

Katz Fractal Dimension (per channel).

[compute_zero_crossings](https://mne.tools/mne-features/generated/mne_features.univariate.compute_zero_crossings.html#mne_features.univariate.compute_zero_crossings)(data[, threshold])
	

Number of zero-crossings (per channel).

[compute_line_length](https://mne.tools/mne-features/generated/mne_features.univariate.compute_line_length.html#mne_features.univariate.compute_line_length)(data)
	

Line length (per channel).

[compute_spect_slope](https://mne.tools/mne-features/generated/mne_features.univariate.compute_spect_slope.html#mne_features.univariate.compute_spect_slope)(sfreq, data[, fmin, …])
	

Linear regression of the the log-log frequency-curve (per channel).

[compute_spect_entropy](https://mne.tools/mne-features/generated/mne_features.univariate.compute_spect_entropy.html#mne_features.univariate.compute_spect_entropy)(sfreq, data[, …])
	

Spectral Entropy (per channel).

[compute_svd_entropy](https://mne.tools/mne-features/generated/mne_features.univariate.compute_svd_entropy.html#mne_features.univariate.compute_svd_entropy)(data[, tau, emb])
	

SVD entropy (per channel).

[compute_svd_fisher_info](https://mne.tools/mne-features/generated/mne_features.univariate.compute_svd_fisher_info.html#mne_features.univariate.compute_svd_fisher_info)(data[, tau, emb])
	

SVD Fisher Information (per channel).

[compute_energy_freq_bands](https://mne.tools/mne-features/generated/mne_features.univariate.compute_energy_freq_bands.html#mne_features.univariate.compute_energy_freq_bands)(sfreq, data[, …])
	

Band energy (per channel).

[compute_spect_edge_freq](https://mne.tools/mne-features/generated/mne_features.univariate.compute_spect_edge_freq.html#mne_features.univariate.compute_spect_edge_freq)(sfreq, data[, …])
	

Spectal Edge Frequency (per channel).

[compute_wavelet_coef_energy](https://mne.tools/mne-features/generated/mne_features.univariate.compute_wavelet_coef_energy.html#mne_features.univariate.compute_wavelet_coef_energy)(data[, wavelet_name])
	

Energy of Wavelet decomposition coefficients (per channel).

[compute_teager_kaiser_energy](https://mne.tools/mne-features/generated/mne_features.univariate.compute_teager_kaiser_energy.html#mne_features.univariate.compute_teager_kaiser_energy)(data[, …])
	

Compute the Teager-Kaiser energy.
Bivariate features

Functions

[get_bivariate_funcs](https://mne.tools/mne-features/generated/mne_features.bivariate.get_bivariate_funcs.html#mne_features.bivariate.get_bivariate_funcs)(sfreq)
	

Mapping between aliases and bivariate feature functions.

[compute_max_cross_corr](https://mne.tools/mne-features/generated/mne_features.bivariate.compute_max_cross_corr.html#mne_features.bivariate.compute_max_cross_corr)(sfreq, data[, …])
	

Maximum linear cross-correlation.

[compute_phase_lock_val](https://mne.tools/mne-features/generated/mne_features.bivariate.compute_phase_lock_val.html#mne_features.bivariate.compute_phase_lock_val)(data[, include_diag])
	

Phase Locking Value (PLV).

[compute_nonlin_interdep](https://mne.tools/mne-features/generated/mne_features.bivariate.compute_nonlin_interdep.html#mne_features.bivariate.compute_nonlin_interdep)(data[, tau, emb, …])
	

Measure of nonlinear interdependence.

[compute_time_corr](https://mne.tools/mne-features/generated/mne_features.bivariate.compute_time_corr.html#mne_features.bivariate.compute_time_corr)(data[, with_eigenvalues, …])
	

Correlation Coefficients (computed in the time domain).

[compute_spect_corr](https://mne.tools/mne-features/generated/mne_features.bivariate.compute_spect_corr.html#mne_features.bivariate.compute_spect_corr)(sfreq, data[, …])


Correlation Coefficients (computed from the power spectrum).