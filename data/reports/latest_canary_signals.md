# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T13:52:28.247481+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.18` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `2.5928` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.5388` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0717` n `13`; crypto_alt avg `-0.3714` n `240`; crypto_major avg `-0.3946` n `8`; equity avg `0.2949` n `169`; fx avg `0.0092` n `6`; index avg `0.031` n `27`; metal avg `-0.0246` n `21`; unknown avg `0.6216` n `1274`
- 1h: commodity avg `0.1594` n `13`; crypto_alt avg `0.0762` n `240`; crypto_major avg `0.3043` n `8`; equity avg `0.364` n `169`; fx avg `0.0151` n `6`; index avg `0.0236` n `27`; metal avg `0.0692` n `21`; unknown avg `-0.1327` n `1256`
- 4h: commodity avg `0.166` n `13`; crypto_alt avg `1.1962` n `240`; crypto_major avg `2.7048` n `8`; equity avg `1.4205` n `169`; fx avg `0.0549` n `6`; index avg `0.1113` n `27`; metal avg `0.112` n `21`; unknown avg `22.6677` n `1244`
- 24h: commodity avg `-0.2335` n `13`; crypto_alt avg `-0.775` n `240`; crypto_major avg `2.6796` n `8`; equity avg `-0.0755` n `169`; fx avg `0.1979` n `6`; index avg `0.0181` n `27`; metal avg `0.1038` n `21`; unknown avg `99.2596` n `1084`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1457`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1011`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0697`, n `668`, weak_sample_signal
