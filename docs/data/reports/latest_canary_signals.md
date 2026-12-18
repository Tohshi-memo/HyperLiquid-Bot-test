# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T00:07:29.196858+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.7376` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.6389` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0272` n `13`; crypto_alt avg `0.5316` n `240`; crypto_major avg `0.7432` n `8`; equity avg `0.0049` n `170`; fx avg `-0.047` n `6`; index avg `-0.0436` n `27`; metal avg `0.0237` n `21`; unknown avg `0.5802` n `1245`
- 1h: commodity avg `-0.0738` n `13`; crypto_alt avg `-0.5317` n `240`; crypto_major avg `-0.7204` n `8`; equity avg `-0.3623` n `170`; fx avg `-0.048` n `6`; index avg `-0.1166` n `27`; metal avg `-0.0023` n `21`; unknown avg `4.082` n `1243`
- 4h: commodity avg `-0.0121` n `13`; crypto_alt avg `-1.0787` n `240`; crypto_major avg `-1.8705` n `8`; equity avg `-1.8043` n `170`; fx avg `-0.056` n `6`; index avg `-0.2316` n `27`; metal avg `-0.1329` n `21`; unknown avg `5.9759` n `1197`
- 24h: commodity avg `0.2033` n `13`; crypto_alt avg `3.9368` n `240`; crypto_major avg `3.0716` n `8`; equity avg `3.0787` n `170`; fx avg `-0.1082` n `6`; index avg `0.2856` n `27`; metal avg `0.586` n `21`; unknown avg `290.0695` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1785`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1693`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1632`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1582`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1482`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
