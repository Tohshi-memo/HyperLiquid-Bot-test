# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T23:52:31.466602+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.5485` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.4095` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.963` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.007` n `13`; crypto_alt avg `-0.1337` n `239`; crypto_major avg `-0.1972` n `8`; equity avg `0.0215` n `168`; fx avg `-0.005` n `6`; index avg `-0.0147` n `27`; metal avg `-0.0586` n `21`; unknown avg `0.324` n `1265`
- 1h: commodity avg `0.0066` n `13`; crypto_alt avg `0.6417` n `239`; crypto_major avg `0.625` n `8`; equity avg `0.4991` n `168`; fx avg `0.0017` n `6`; index avg `0.0497` n `27`; metal avg `-0.0135` n `21`; unknown avg `1.1396` n `1259`
- 4h: commodity avg `0.0599` n `13`; crypto_alt avg `2.2164` n `239`; crypto_major avg `2.4694` n `8`; equity avg `0.5064` n `168`; fx avg `0.0033` n `6`; index avg `0.0106` n `27`; metal avg `-0.0791` n `21`; unknown avg `56.4246` n `1205`
- 24h: commodity avg `-0.2674` n `13`; crypto_alt avg `1.5625` n `239`; crypto_major avg `1.0944` n `8`; equity avg `2.8007` n `168`; fx avg `-0.265` n `6`; index avg `0.2888` n `27`; metal avg `-0.5692` n `21`; unknown avg `147.8025` n `1091`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.053`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0524`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0493`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0454`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0452`, n `668`, weak_sample_signal
