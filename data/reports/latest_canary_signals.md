# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T02:52:23.277804+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.4543` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.3665` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.3603` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.1909` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.09` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0117` n `13`; crypto_alt avg `-0.0916` n `240`; crypto_major avg `-0.1758` n `8`; equity avg `-0.1044` n `169`; fx avg `0.0028` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0136` n `21`; unknown avg `0.0716` n `1270`
- 1h: commodity avg `0.0333` n `13`; crypto_alt avg `0.8304` n `240`; crypto_major avg `0.2592` n `8`; equity avg `0.4108` n `169`; fx avg `0.0333` n `6`; index avg `0.0565` n `27`; metal avg `0.044` n `21`; unknown avg `2.4235` n `1256`
- 4h: commodity avg `-0.0706` n `13`; crypto_alt avg `-2.1312` n `240`; crypto_major avg `-2.4309` n `8`; equity avg `-0.24` n `169`; fx avg `0.0366` n `6`; index avg `-0.0644` n `27`; metal avg `0.0234` n `21`; unknown avg `-0.2883` n `1234`
- 24h: commodity avg `-0.8567` n `13`; crypto_alt avg `-13.06` n `240`; crypto_major avg `-13.6843` n `8`; equity avg `-3.2832` n `169`; fx avg `0.0588` n `6`; index avg `-0.3813` n `27`; metal avg `0.6073` n `21`; unknown avg `0.7695` n `1015`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1245`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
