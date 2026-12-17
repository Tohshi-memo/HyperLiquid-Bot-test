# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T18:07:39.157176+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.1421` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.8494` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0174` n `13`; crypto_alt avg `-0.06` n `240`; crypto_major avg `-0.0811` n `8`; equity avg `0.0512` n `170`; fx avg `0.0022` n `6`; index avg `0.0081` n `27`; metal avg `0.0266` n `21`; unknown avg `-0.1958` n `1260`
- 1h: commodity avg `-0.0179` n `13`; crypto_alt avg `0.1778` n `240`; crypto_major avg `-0.0643` n `8`; equity avg `0.0513` n `170`; fx avg `-0.0336` n `6`; index avg `0.0302` n `27`; metal avg `0.1734` n `21`; unknown avg `0.6623` n `1256`
- 4h: commodity avg `-0.0357` n `13`; crypto_alt avg `2.053` n `240`; crypto_major avg `2.1064` n `8`; equity avg `2.3236` n `170`; fx avg `0.0327` n `6`; index avg `0.3105` n `27`; metal avg `0.257` n `21`; unknown avg `-0.1121` n `1240`
- 24h: commodity avg `0.3654` n `13`; crypto_alt avg `7.1897` n `240`; crypto_major avg `7.989` n `8`; equity avg `6.8854` n `170`; fx avg `-0.1418` n `6`; index avg `0.6464` n `27`; metal avg `1.1972` n `21`; unknown avg `9.1066` n `1094`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1888`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1756`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1634`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1624`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1549`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.07`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0574`, n `668`, weak_sample_signal
